id: active-dmarc-monitoring-when-reports-stop
title: Active DMARC Monitoring: What to Do When Aggregate Reports Stop Arriving
subtitle: Why setting a strict DMARC policy isn't enough if your RUA collector falls silent, and how to audit your domain's telemetry in Dymmer.
date: 2026-12-01
author: manuel
category: Email & DNS
tags: Email, DMARC, Deliverability, DNS, RUA, Monitoring, Dymmer
language: en
alternate: monitorizacion-activa-dmarc-informes-agregados
summary: Learn why DMARC aggregate reports (RUA) can suddenly stop arriving, how Dymmer's new silent collector watch worker safeguards deliverability telemetry, and step-by-step techniques to troubleshoot missing reports.

In our foundational guide on [how to keep your email out of spam](/en/posts/how-to-keep-your-email-out-of-spam/), we examined the essential authentication triad: **SPF**, **DKIM**, and **DMARC**. For many organizations, the journey toward total domain protection feels complete once they enforce a strict policy and publish their aggregate reporting directive:

```text
v=DMARC1; p=reject; rua=mailto:dmarc-reports@yourdomain.com; pct=100;
```

With this DNS record in place, major mail receivers worldwide (Google, Microsoft, Yahoo, Apple, Comcast, etc.) actively reject unauthorized spoofing attempts and dispatch daily XML summaries compressed with gzip detailing their observed traffic.

Yet this is precisely where many administrators fall into the **DMARC blind spot**: **DMARC is not a set-and-forget security badge; it is a live, continuous telemetry stream**.

What happens if, without warning, those reports simply stop arriving? If your collector goes silent for days or weeks, does it mean that nobody is impersonating your brand... or does it mean your collection pipeline is broken and you are operating completely in the dark?

In this guide, we break down why DMARC aggregate reports stop arriving, how to audit the entire delivery chain, and how **Dymmer**'s automated background monitoring alerts administrators before silent failures undermine domain deliverability.

---

## 1. The Anatomy of the RUA Report Pipeline

To troubleshoot why reports might stall, let's trace how telemetry travels from receiver to dashboard:

```mermaid
sequenceDiagram
    autonumber
    actor Sender as Sending MTA
    participant DNS as Sender DNS
    actor Receiver as Mail Receiver (Google / Microsoft)
    participant Collector as Dymmer DMARC Collector
    actor Admin as Dymmer Administrator

    Sender->>Receiver: SMTP Transaction (Email Delivery)
    Receiver->>DNS: Query TXT _dmarc.yourdomain.com
    DNS-->>Receiver: v=DMARC1; p=reject; rua=mailto:dmarc@...
    Note over Receiver: Evaluates SPF & DKIM alignments.<br/>Aggregates statistics in 24h rolling windows.
    Receiver->>Collector: Daily email with compressed XML payload (.gz)
    Collector->>Collector: XML Parser: Ingests IPs, volume, and verdicts
    Note over Collector,Admin: If 3 consecutive days elapse with no deposits:<br/>Automated Silent Collector Alert triggered!
    Collector-->>Admin: Dymmer Dashboard Alert: DMARC Collector Silent
```

1. **Aggregation Window:** Inbound email providers collect message telemetry over 24-hour windows (typically 00:00 UTC to 23:59 UTC).
2. **Standardized XML Serialization:** Receivers format these metrics following the [RFC 7489](https://datatracker.ietf.org/doc/html/rfc7489) XML schema, specifying every connecting IP, SPF validation, DKIM cryptographic signature validity, and final policy enforcement.
3. **Email Dispatch:** The XML document is compressed into `.gz` or `.zip` format and emailed as an attachment to the mailboxes declared in `rua=`.
4. **Ingestion and Deposition:** Your DMARC collector or mailbox service ingests the email, parses the payload, extracts raw telemetry, and updates your alignment dashboards.

---

## 2. Why Do DMARC Collectors Go Silent?

When a collector stops recording incoming reports, the underlying cause almost always falls into one of three operational categories:

### A. Missing External Domain Verification
If your reporting address resides on a different domain than the sender (for instance, your sending domain is `acme-store.com`, but your `rua` address is `mailto:reports@dymmer.com`), [RFC 7489 (Section 7.1)](https://datatracker.ietf.org/doc/html/rfc7489#section-7.1) requires explicit authorization published on the recipient domain:

```text
acme-store.com._report._dmarc.dymmer.com. IN TXT "v=DMARC1;"
```

If this record is missing, misconfigured, or deleted, providers like Google and Microsoft **silently discard the reports** to prevent malicious actors from using DMARC telemetry to mailbomb third parties.

### B. Inbound Mail Filtering and Storage Limits
RUA reports carry binary attachments (`.xml.gz`). If your receiving mail server or edge spam filter (e.g., SpamAssassin, Rspamd):
* Drops emails containing compressed binary attachments due to overzealous security heuristics.
* Exceeds storage quotas on the dedicated ingestion mailbox.
* Imposes aggressive greylisting policies that conflict with high-volume automated dispatch daemons.

The sending MTA will retry for up to 48 hours before dropping the report entirely.

### C. Syntax Errors in the DNS Record
A seemingly minor typo in your DNS zone file can invalidate the entire `rua` directive:
* Omitting the mandatory `mailto:` URI scheme (`rua=dmarc@yourdomain.com` is invalid; it must read `rua=mailto:dmarc@yourdomain.com`).
* Accidentally pasting curly/smart quotes from rich text editors.
* Exceeding UDP packet size limits without working TCP fallback or EDNS0 support.

---

## 3. Automated Detection in Dymmer: DMARC Collector Silent Watch

The greatest operational risk in email infrastructure is the illusion of safety: assuming everything is functioning smoothly simply because no customer complaints have surfaced, while subtle misconfigurations leave your domain unprotected.

To safeguard domain operators, **Dymmer** includes a dedicated background monitor (`DmarcCollectorWatchWorker`) running daily at 08:00 UTC:

* **Configurable Silence Threshold:** If a mail server is configured to collect DMARC telemetry and **3 consecutive days** elapse without a single valid XML report being deposited (`dmarc_collector_silent_days`), Dymmer generates an immediate priority alert card for account administrators.
* **Alert Hygiene:** Notification cards persist until reviewed, preventing duplicates from cluttering notifications. If the silence continues the following day, reminders ensure the team takes action.

```text
System Notice:
"The DMARC collector for mail.yourdomain.com has not received or processed
any aggregate reports for the last 3 days. Verify that your _dmarc DNS record
is valid and that inbound mail routing to your reporting mailbox is functioning."
```

---

## 4. Step-by-Step Troubleshooting Checklist

If you receive a silent collector notice or suspect telemetry has dropped off, follow this step-by-step diagnostic sequence:

### 1. Validate the Live DMARC Record Syntax
Inspect the published TXT record using `dig`:

```bash
dig _dmarc.yourdomain.com TXT +short
```

Confirm that:
* It starts strictly with `v=DMARC1;`.
* The reporting target includes the `mailto:` scheme: `rua=mailto:...`.
* Multiple reporting destinations are comma-separated: `rua=mailto:d1@example.com,mailto:d2@example.com`.

### 2. Verify Destination MX Records
If your reporting address points to `rua=mailto:dmarc@reports.yourdomain.com`, ensure the `reports.yourdomain.com` subdomain has its own valid MX records pointing to live mail exchangers:

```bash
dig reports.yourdomain.com MX +short
```

### 3. Check Mail Delivery Logs on the Ingestion Server
If you manage your own mail server (such as Postfix on FreeBSD or Linux), search for inbound sessions from major report senders (`google.com`, `yahoodns.net`, `protection.outlook.com`):

```bash
grep -i "dmarc" /var/log/maillog | grep -i "status=sent"
```

Look for bounces with `550`, `552` (mailbox full), or `554` (rejected by policy). Ensure `message_size_limit` in Postfix is set to at least 10 MB to accommodate dense aggregate reports.

---

## 5. Conclusion: True Security Requires Active Telemetry

Enforcing a strict DMARC policy (`p=reject`) is the gold standard for protecting your brand against spoofing and phishing. But authentication without telemetry leaves you blind to infrastructure changes and delivery degradation.

With **Dymmer**'s active monitoring, your domain isn't just protected against external attackers—it's shielded from silent internal configuration drift. When reports stop flowing, Dymmer alerts you before deliverability suffers.
