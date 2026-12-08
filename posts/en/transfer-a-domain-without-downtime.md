id: transfer-a-domain-without-downtime
title: Transferring a Domain Without Web or Email Downtime: Auth Codes, Special TLDs, and DNS Prep
subtitle: How to move your domain to a new registrar step by step with zero service interruption, what each extension requires, and what to verify before and after the transfer.
date: 2026-12-08
author: manuel
category: Domains & DNS
tags: Domains, DNS, Transfer, Auth Code, EPP, Email, Dymmer
language: en
alternate: transferir-un-dominio-sin-cortes
summary: Practical guide to transferring a domain without losing website traffic or emails: unlocking, Auth/EPP codes (including .es and .se), pre-staging your DNS zone, separating holder and billing details, and post-transfer verification with dig.

Moving a domain to a new registrar almost always raises the same concern for any team: *"Will our website go offline for days? Are we going to drop customer emails while the transfer runs?"*

The short answer is **no — as long as you prepare properly**. A domain transfer only changes **which registrar manages the registration administratively** (renewals, WHOIS contacts, and delegation); it does **not** touch your web hosting or mail server, and it does not need to interrupt DNS resolution for even a single second.

Outages during domain migrations almost never come from the transfer protocol itself. They come from two avoidable mistakes: switching nameservers before cloning all existing DNS records (especially email records), or starting a transfer while the domain is still locked or 48 hours away from expiring.

In this guide, we walk through every step to execute a clean, zero-downtime transfer into **Dymmer**, covering special TLD rules like `.es` and `.se` and the exact `dig` checks to confirm everything stayed online.

---

## 1. What Actually Happens During a Domain Transfer

It helps to separate two operations that people often treat as one:

1. **Transferring the registrar:** moving contractual management of the domain from the losing registrar to the gaining registrar (such as Dymmer). During this process, your **existing nameservers stay intact**, so websites and email continue resolving without interruption.
2. **Migrating the DNS zone:** changing the domain's authoritative nameservers so records (`A`, `AAAA`, `CNAME`, `MX`, `TXT`) are served from the new provider. You can do this **before** or **after** the transfer — just never blindly.

```mermaid
sequenceDiagram
    autonumber
    actor Holder as Domain Holder
    participant Losing as Losing Registrar
    participant Dymmer as Dymmer (Gaining)
    participant Registry as TLD Registry (ICANN / Red.es)

    Holder->>Losing: Unlock domain and request Auth Code
    Losing-->>Holder: Provides Auth Code (panel or email)
    Holder->>Dymmer: Submits transfer with Auth Code and contacts
    Dymmer->>Registry: Sends EPP transfer request
    Registry->>Losing: Notifies outgoing transfer request
    Losing->>Holder: Emails transfer approval / denial link
    Holder->>Losing: Approves transfer
    Registry-->>Dymmer: Confirms transfer completed
    Note over Holder,Dymmer: Existing nameservers remain active: 0 seconds of downtime
```

---

## 2. Pre-Transfer Checklist

Before clicking *Transfer*, spend ten minutes verifying these five items at your current registrar. They prevent automatic rejections and multi-day delays:

### 1. Disable the transfer lock
Most generic domains (`.com`, `.net`, `.org`, `.dev`, etc.) keep `clientTransferProhibited` enabled by default for security. Open your current registrar's dashboard and disable **Transfer Lock** (also called *Registrar Lock*).

You can check the live status with `whois`:

```bash
whois yourdomain.tld | grep -i "Domain Status"
```

If `clientTransferProhibited` is still listed, the registry will reject the transfer request immediately.

### 2. Check the ICANN 60-day transfer lock
Under ICANN rules for gTLDs, a domain cannot be transferred if:
* It was registered less than **60 days** ago.
* It was transferred less than **60 days** ago.
* At certain registrars, if you recently changed key registrant fields without opting out of the change-of-registrant lock.

### 3. Leave enough buffer before expiration
Do not wait until the final week before expiry. A transfer can finish in a few hours (when manually approved) or take **5 to 7 calendar days**. Start the process at least **15 days before expiration** to stay well clear of grace or redemption periods.

### 4. Verify the registrant email and WHOIS privacy
The losing registrar will send an email allowing you to approve (or expedite) the transfer. Make sure the holder's email address is active and monitored. If you use a WHOIS privacy proxy that blocks administrative messages, disable it temporarily until the transfer completes.

### 5. Obtain the Authorization Code (Auth Code / EPP)
The **Auth Code** (also called *Auth ID*, *EPP code*, or *transfer secret*) is the credential proving you authorize the move.

Two practical details to keep in mind:
* **Every TLD requires an Auth Code today**, including **`.es`** (Red.es made Auth Codes mandatory in 2024) and **`.se`**.
* **Not every registrar displays the code directly in the UI.** Some show it in the control panel, while others — due to registrar or registry security policies — only allow requesting that it be **emailed directly to the domain holder**. In Dymmer, when a domain is managed through a registrar with that behavior, the domain page lets you trigger that email request directly.

---

## 3. Special Rules by TLD

While the overall workflow is consistent, registries differ on required holder identification and how expiration dates behave:

| Extension (TLD) | Auth Code Required? | Extra Holder Details | Effect on Expiration Date |
| --- | --- | --- | --- |
| **gTLDs (`.com`, `.net`, `.org`, `.io`, `.dev`)** | Yes, mandatory | Standard ICANN contact fields (name, email, phone, address) | Usually adds **+1 year** (up to the 10-year cap) |
| **`.es`, `.com.es`, `.org.es`** | Yes, mandatory (since 2024) | **Identification type and number** (NIF, NIE, CIF, or passport) | **Keeps** the existing expiration date (transfer does not renew) |
| **`.se`** | Yes, mandatory | Holder or company **identification number** | Depends on registry rules; check the transfer summary before confirming |
| **`.eu`** | Yes, mandatory | EU / EEA residency or citizenship requirement | Usually extends registration by one additional year |

*(Before confirming payment in Dymmer, the provider selection step explicitly shows the transfer fee and whether the expiration date stays as-is).*

---

## 4. How to Guarantee Zero Web or Email Downtime (DNS Prep)

This is the single most important part of a clean migration. You have two safe paths:

### Strategy A: Keep your current DNS during the transfer (simplest)
If your current DNS provider is independent and working fine (for example, Cloudflare or a DNS service you are not cancelling right away), **leave your nameservers untouched while the transfer runs**. The registrar change happens silently in the background and your records never skip a beat. Once the domain is active in Dymmer, you can migrate DNS on your own schedule.

### Strategy B: Move the DNS zone to Dymmer too (zero downtime)
If your losing registrar shuts down DNS hosting the moment a domain leaves their account, **stage the new DNS zone before changing delegation**:

1. **Export or inventory every active record** from your old provider:
   * Web: `A`, `AAAA`, `CNAME` (`@`, `www`, and subdomains).
   * Email: `MX`, **SPF** `TXT`, **DKIM** keys (`*._domainkey`), **DMARC** policy (`_dmarc`), and third-party verification records (`google-site-verification`, etc.).
2. **Lower TTLs to `300` seconds** (5 minutes) at the old provider 24–48 hours in advance if you also plan to change target IPs, so resolver caches refresh quickly.
3. **Create the zone in Dymmer and populate all records** before changing nameservers. Dymmer's **New Zone** form displays the exact nameservers your domain will need.
4. **Verify that the new zone returns identical answers** by querying one of Dymmer's nameservers directly before updating delegation:

```bash
# Compare your current live DNS answers against Dymmer's nameserver
dig +short A yourdomain.tld
dig +short MX yourdomain.tld
dig +short TXT yourdomain.tld

# Direct query against the new nameserver before delegating
dig @ns1.dymmer.com +short A yourdomain.tld
dig @ns1.dymmer.com +short MX yourdomain.tld
dig @ns1.dymmer.com +short TXT _dmarc.yourdomain.tld
```

Only once every answer matches 100% should you switch the domain's nameservers. Throughout propagation, both the old and new nameservers return identical answers: **zero downtime**.

If you want to connect your hosting or fine-tune records afterward, see our guide [I bought a domain, now what?](/en/posts/i-bought-a-domain-now-what/).

---

## 5. Step-by-Step Transfer in Dymmer

With the domain unlocked and your Auth Code ready, **Domains → Transfer Domain** in Dymmer guides you through five straightforward steps:

1. **Search:** enter your full domain name (e.g. `mycompany.com` or `mycompany.es`).
2. **Select provider:** Dymmer displays available registrar options for that TLD, the transfer price (or whether it is free), and how expiration is handled.
3. **Contacts and Auth ID:**
   * Enter the **Auth ID** provided by your current registrar.
   * Review the **holder details** (prefilled from your profile), along with any TLD-specific fields such as ID type/number for `.es` or identification number for `.se`.
   * **Holder vs. billing details:** in the same step, you can reuse the holder's details for **billing** or enter separate billing details — especially useful for agencies or technical teams managing domains on behalf of clients or separate legal entities.
4. **Payment:** if your Dymmer balance covers the cost, it is used directly; otherwise you can pay via **PayPal** or **Stripe**. If a transfer is cancelled or rejected, your balance charge is returned / you are not charged unless accepted.
5. **Confirm:** review the summary and submit the request. Keep an eye on the holder's inbox to approve the confirmation email from your losing registrar.

---

## 6. Post-Transfer Verification

Once Dymmer notifies you that the transfer is complete, run a quick two-minute sanity check:

```bash
# 1. Confirm delegated nameservers
dig +short NS yourdomain.tld

# 2. Confirm web (IPv4/IPv6) and email (MX + SPF + DMARC)
dig +short A yourdomain.tld
dig +short MX yourdomain.tld
dig +short TXT yourdomain.tld
dig +short TXT _dmarc.yourdomain.tld
```

Then wrap up with two quick hygiene checks on the domain page in Dymmer:
* **Re-enable the transfer lock** to guard against unauthorized transfer requests.
* **Inspect the Mail Security tab** if your email runs through Dymmer; for a full deliverability checklist after any DNS change, see our guide on [SPF, DKIM, and DMARC](/en/posts/how-to-keep-your-email-out-of-spam/).

With your DNS zone staged ahead of time and your Auth Code ready, moving a domain stops being a stressful cutover and becomes a routine, zero-downtime operation completely invisible to your users.
