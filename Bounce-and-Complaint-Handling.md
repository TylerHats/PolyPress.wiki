# Bounce & Complaint Handling

PolyPress processes hard bounces, spam complaints, and suppression rules through HMAC-verified IMAP polling, incoming provider webhooks, SMTP delivery diagnostics, and a tenant-wide Global Suppression List.

---

## 📥 IMAP Mailbox Scanners (HMAC-Signed VERP)

If you deliver emails directly or via an SMTP service that routes DSN bounces back to a bounce mailbox:
1.  Navigate to **Mailing Configurations** -> **Bounce Handling Settings**.
2.  Configure the **Bounce/Reply Envelope Email Address**, IMAP host/port/credentials, and optionally enable **HMAC-Signed VERP Return-Path** (enabled by default).
3.  Outbound messages embed an HMAC-SHA256 signature in both the VERP `Return-Path` (`local+pp-<tenant>-<camp>-<sub>-<qitem>-<hmac>@domain`) and the `X-PolyPress-Bounce-Sig` header.
4.  When the background bounce worker polls `INBOX`, it **only accepts** DSNs and ARF spam reports whose VERP address or `X-PolyPress-Bounce-Sig` passes constant-time HMAC verification for that tenant—preventing forged bounce emails from suppressing legitimate subscribers.
    *   **Delivery Status Notifications (DSNs)**: Flags the subscriber as `bounced` and adds them to the suppression list (`hard_bounce`).
    *   **Feedback Loops (ARF)**: Flags the subscriber as `spam`, adds them to the suppression list (`complaint`), and emits `subscriber.complaint`.

---

## 🚫 Tenant-Wide Global Suppression List

Bounced, complained, unsubscribed, and manually blocked emails are recorded in a tenant-wide **Global Suppression List** (`suppressions` table):
*   Suppressing an address propagates across **every list** in that workspace so a contact who bounced or complained on List A will not be re-mailed via List B.
*   Campaign launches, target previews, automations, CSV imports, embedded signup forms, and Developer API sends automatically honor the suppression list.
*   Manage, search, add, or manually remove suppressed addresses under **Mailing Configurations -> Global Suppression List**.

---

## ⚡ Incoming Webhooks (External SMTP Relays)

When using an external SMTP relay, configure your provider to POST bounce and complaint events directly to PolyPress:

```
POST /api/embed/bounces/webhook/{provider}/{tenant_id}?token={bounce_webhook_token}
```

Supported providers under **Mailing Configurations -> Bounce Handling Settings**:
*   **SendGrid**: Enable `Bounced` and `Spam Reports` Event Webhooks.
*   **Mailgun**: Configure webhooks for `Permanent Failure` and `Spam Complaint`.
*   **Postmark**: Enable `Bounce` and `Spam Complaint` webhooks.
*   **Amazon SES**: Point SES Feedback Notifications to an HTTPS SNS topic subscription using the generated PolyPress webhook URL.

If a webhook token is exposed, click the rotate icon in **Bounce Handling Settings** to generate a new secret token immediately.
