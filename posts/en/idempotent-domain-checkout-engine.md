id: idempotent-domain-checkout-engine
title: Domain Purchases Without Phantom Charges: Designing an Idempotent Checkout Engine for Unreliable Registrars
subtitle: PostgreSQL row-locked balance reservations, durable Oban execution, and uncertain-call reconciliation so you never get double-charged or lose a domain.
date: 2026-12-15
author: manuel
category: Domains & DNS
tags: Domains, Checkout, Idempotency, Elixir, Oban, PostgreSQL, Payments, Architecture
language: en
alternate: motor-checkout-idempotente-dominios
summary: Inside Dymmer's durable domain checkout engine for purchases, renewals, restores, and transfers: balance reservations before calling registrars, reconciling uncertain calls instead of blind retries, and safe payments with balance, PayPal, or Stripe.

Buying, renewing, or transferring a domain looks effortless in the browser: you click confirm, pay, and two seconds later the domain shows up in your dashboard. Beneath that single button, however, sits a textbook distributed-systems problem.

Every domain operation coordinates **three independent systems** that share no distributed transaction:

1. **The payment gateway or account balance** (account funds, PayPal, or Stripe).
2. **Dymmer's database** (orders, invoices, domains, and cart state).
3. **An external domain registrar** (Netim, ResellBiz, etc.), which in turn negotiates with the TLD registry over EPP.

Now picture an uncomfortable but inevitable Internet failure: we dispatch a registration or renewal call to the registrar, and three seconds later **the TCP connection times out** or a node restarts before the HTTP response comes back.

Did the registrar create the domain, or did the request die on the wire?

If a system responds with a **blind retry**, it can renew a domain twice or trigger a double charge. Conversely, if it assumes failure and refunds immediately without checking what happened, the domain may end up registered out of sync with the customer's account.

At **Dymmer**, we built our checkout engine around one strict rule:

> **An uncertain external call requires reconciliation, never blind replay.**

Here is a look inside how this engine works in Elixir, PostgreSQL, and Oban — and what guarantees it provides whether you pay with account balance, Stripe, or PayPal.

---

## 1. The Lifecycle of a Durable Domain Operation

Instead of running registrar calls inside a fragile HTTP request that aborts if you close the tab or hit a transient blip, every purchase, renewal, restore, and transfer in Dymmer flows through the same durable engine (`Dymmer.Carts.Checkout`) backed by **Oban** queues.

The engine also enforces a simple invariant: **at most one open order per domain and action**. Reloading the page, double-clicking, or revisiting the renewal screen while an operation is in progress shows the active status and refuses to spawn a duplicate order.

```mermaid
stateDiagram-v2
    [*] --> Queued: Payment authorized or balance reserved
    Queued --> CallingRegistrar: Checkout worker picks up item
    CallingRegistrar --> Confirmed: Registrar confirms success
    CallingRegistrar --> Refused: Definitive registrar refusal
    CallingRegistrar --> Queued: Local rate limit (growing backoff)
    CallingRegistrar --> Tracking: Registrar returns async operation ID
    CallingRegistrar --> Uncertain: Timeout or network drop

    Tracking --> Confirmed: Provider.track confirms success
    Tracking --> Refused: Provider.track confirms failure

    Uncertain --> Confirmed: Provider.verify proves success
    Uncertain --> Queued: Provider.verify proves nothing done
    Uncertain --> AdminReview: No proof after 24h or 3 attempts

    Confirmed --> [*]: Capture hold, book domain and invoice
    Refused --> [*]: Release hold or authorization and notify
    AdminReview --> [*]
```

---

## 2. Row-Locked Balance Reservations: Never Double-Spend Funds

One of the subtlest bugs in account-balance systems is concurrency: a user holds €20, kicks off two €15 orders simultaneously, and both check the balance in the same millisecond before either deducts anything.

Dymmer separates **accounting balance** from **available balance** using **idempotent reservations**:

1. **Pessimistic profile lock:** before reserving funds, a PostgreSQL transaction locks the user's profile row with `SELECT ... FOR UPDATE`. Two concurrent operations that cannot both fit cannot both reserve funds.
2. **One reservation key per cart item (`cart:<id>`):** each item holds at most one reservation. If a step retries before reaching the registrar, it reuses its existing hold rather than locking funds twice.
3. **True available balance:** every debit checks `accounting_balance - held_reservations`. The accounting balance itself does **not** change until the registrar confirms the outcome.
4. **Atomic capture or clean release:**
   * When the registrar **confirms** execution, the reservation is **captured** inside the exact same SQL transaction that records the domain and issues the invoice.
   * When the registrar returns a **definitive refusal**, the reservation is **released** immediately and the funds become spendable again.
   * When the outcome is **uncertain**, the reservation remains **held** while reconciliation verifies what actually happened.

### What about direct PayPal and Stripe payments?
Direct gateway purchases and transfers flow through the very same checkout engine using **payment authorizations** (*holds*): funds are authorized up front and only finalized once the operation succeeds. As an added security safeguard, transfer **Auth Codes** are scrubbed automatically as soon as the transfer item reaches a terminal state.

---

## 3. Distinguishing Four Very Different Registrar Outcomes

A common mistake when integrating external APIs is collapsing every failure into a single boolean (`ok` vs `error`). In production with domain registrars there are **four distinct outcomes**, each requiring a tailored strategy:

| Outcome | What Actually Happened | How Dymmer Handles It | What Happens to Funds |
| --- | --- | --- | --- |
| **Local rate limit / throttling** | The call **never left** toward the registrar | The Oban job snoozes with a growing backoff instead of failing | Reservation stays held until execution |
| **Definitive refusal** | The registrar returned a clear rejection (e.g. domain already taken or validation fault) | Item closes cleanly with zero reconciliation and notifies the customer | Reservation released / authorization voided immediately |
| **Open async operation** | The registrar accepted the call and returned an operation ID (common with Netim) | Item enters `provider_tracking` and polls `Provider.track` until completion | Reservation held until final status |
| **Uncertain call** | Timeout, TCP reset, or process crash right after sending the call | **Never blindly replayed.** Enters reconciliation via `Provider.verify` | Reservation held until proven |

The engine also prevents cascading congestion by capping how many concurrent operations a single customer can have waiting at the same registrar, and strictly refuses to operate on registrars configured in observation-only mode.

---

## 4. Automatic Reconciliation of Uncertain Calls (`CartUncertainWorker`)

Before an outbound call leaves Dymmer, the engine persists the exact start timestamp in the database.

Every **2 minutes**, a dedicated Oban worker (`CartUncertainWorker`) inspects uncertain items and active async operations using a growing backoff schedule:

1. **Query the registrar for proof (`Provider.verify`):** inspects Netim or ResellBiz directly to determine whether the domain was actually created or whether its expiration date moved forward as requested.
2. **Advance only with proof:**
   * **Proven completed:** books the domain or updated expiration date using the registrar's authoritative data and captures the hold.
   * **Proven not executed:** safely returns the item to the queue to try again.
   * **Still pending or unknown:** waits for the next reconciliation window.
3. **Human safety net:** if an uncertain item remains unresolved after **24 hours** or the registrar returns three consecutive inconclusive responses, Dymmer raises a `CartUncertain` notification and surfaces the item in a dedicated admin reconciliation view with full context.

---

## 5. What This Means for You as a Customer

All of this internal machinery exists so that managing domains feels boring, reliable, and predictable from the outside:

* **No phantom charges:** you never lose balance or pay for an operation the registrar refused.
* **No accidental double renewals:** neither a double click nor a network drop mid-EPP call will renew your domain twice.
* **Clear visibility:** you can see when an order is in progress, you receive email confirmation when it completes, and we notify you explicitly if a registrar could not fulfill it.
* **Credential hygiene:** sensitive transfer Auth Codes are automatically discarded once the transfer finishes.

If you are planning to move your domains onto a platform engineered to stay safe even when external APIs misbehave, check out our [step-by-step guide to transferring a domain without web or email downtime](/en/posts/transfer-a-domain-without-downtime/).
