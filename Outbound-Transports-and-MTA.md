# Outbound Transports & MTA

PolyPress supports hybrid outbound sending strategies, combining high-speed local MTA direct deliveries with tenant-level relays and host-wide SMTP fallbacks.

---

## 🚀 Direct Send Mode (Internal MTA)

In **Direct Send Mode**, PolyPress behaves as a full Mail Transfer Agent (MTA). It queries DNS servers directly for the `MX` records of recipient email domains, opens SMTP connections to destination servers on port 25, and delivers messages without using third-party relays.

### 1. Reverse PTR (rPTR) & Egress IPs
Direct delivery requires proper DNS setups to prevent spam filters from rejecting your emails:
*   Ensure your sending server's reverse DNS (rPTR) record matches the domain configured in the **Mail Server HELO/EHLO Identity** settings.
*   If your host uses multiple IP interfaces, configure the **Sending IP Override** to force outbound connections through the correct IP.

### 2. DKIM Signature Generation
MTA direct deliveries are signed with 2048-bit RSA key pairs:
1.  Navigate to **Sending Settings** -> **Direct Send**.
2.  Enable DKIM generation to output the public key.
3.  Add the corresponding `TXT` record to your domain's DNS registry (typically using host prefix `polypress._domainkey`).

---

## ⚙️ Tenant-Level SMTP Relays

If port 25 is blocked by your hosting provider, you can configure external SMTP servers (e.g. Resend, Mailgun, Postmark, AWS SES, or SendGrid) on ports 587 or 465 for individual tenants:
*   Configure the SMTP Host name, Port, Username, and Password.
*   Toggle connection security preferences (**Use SSL** or **Use TLS/STARTTLS**).

---

## 🛡️ Global SMTP Relay Fallback

Super Admins can define a host-wide fallback SMTP relay in the **Developer Console**:
*   If a tenant does not have a local SMTP configuration and attempts to dispatch transactional emails or newsletters, the background queue worker automatically redirects the traffic via this global relay.
*   This ensures transactional delivery is maintained even during tenant onboarding.

---

---

## 🧵 Thread Allocation & Connection Pooling

Outbox queue dispatching is managed by multithreaded task workers with persistent connection pooling:
*   **SMTP Connection Pooling**: Workers hold open persistent SMTP connections per recipient domain during batch dispatching, eliminating the overhead of re-establishing TLS handshakes for every email.
*   **Domain Concurrency Locking**: Max concurrent connections to the same domain are locked to a safe high-end threshold (up to 50 max concurrent domain connections) to prevent domain-level rate limiting or IP blocks.
*   **Global & Tenant Thread Limits**: Configure max per-tenant sending thread counts and global sending thread pools in the Admin settings.
*   **Hourly Speed Diagnostics**: Real-time estimated maximum sending capacity (emails/hour) is calculated and displayed for global admins based on active connection pools and thread caps.

---

## 📬 Outbox Queue Controls & Safety

Manage pending and deferred dispatches via the **Outbox Queue Board**:
*   **Flush Queue**: Instantly updates next retry timestamps to immediate execution for all pending and deferred items in the outbox queue.
*   **Purge Queue**: Clears queued emails for a tenant. Includes a 2-stage status progression checkbox (**Increment deferred/failed status for recipients**):
    *   Active subscribers purged with the box checked transition to `Deferred`.
    *   Already-deferred subscribers transition to `Failed` (matching the 3-day transient failure threshold).
*   **Outbox Scope Safety**: Purging strictly targets pending, sending, and deferred outbox items. Historical `sent` and `failed` logs and campaign delivery stats are never deleted or affected by purges.
