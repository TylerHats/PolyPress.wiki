# Outbound Transports & MTA

PolyPress supports hybrid outbound sending strategies, combining local MTA direct deliveries with tenant-level SMTP relays and a host-wide SMTP fallback.

---

## 🚀 Direct Send Mode (Internal MTA)

In **Direct Send Mode**, PolyPress resolves recipient domain `MX` records (falling back to `A` records), connects on outbound port 25 (with `STARTTLS` when advertised), and delivers messages without an external relay.

*   **Opportunistic TLS (Standard Port 25 MTA)**: Enabled per tenant by default (`direct_send_opportunistic_tls = true`), matching standard server-to-server MTA behavior (such as Postfix `smtp_tls_security_level = may`) so port 25 sessions stay encrypted via `STARTTLS` without bouncing when legacy ISP/shared MX hosts present mismatched or self-signed certificates. Disable **Opportunistic TLS** in **Mailing Configurations -> SMTP / Outbound Settings** to require strict CA and hostname verification for that workspace. (External SMTP relays on ports 465/587 always enforce strict certificate verification.)
*   **MX SSRF Protection**: Every resolved MX IP address is checked before connecting—loopback, RFC 1918 private networks, link-local/IMDS (`169.254.0.0/16`), CGNAT, and reserved addresses are blocked (unless `POLYPRESS_ALLOW_PRIVATE_MX=true` is explicitly set).
*   **Bounce Correlation**: Outbound messages include HMAC-signed `X-PolyPress-Bounce-Sig` headers and, when **Bounce Email** and **HMAC-Signed VERP Return-Path** are enabled, an HMAC-tagged `Return-Path` (`local+pp-<tenant>-<camp>-<sub>-<qitem>-<hmac>@domain`).

### 1. Reverse PTR (rPTR) & Diagnostic IP Override
Direct delivery requires proper DNS setup to prevent spam filters from rejecting your emails:
*   Ensure your sending server's reverse DNS (rPTR) record matches the domain configured in **Global Host Settings -> Mail Server HELO/EHLO Identity**.
*   **Sending IP Override**: Overrides the auto-detected public IP used by **Domain Diagnostics** for SPF, reverse PTR, and DNSBL blacklist checks (for example behind NAT). PolyPress connects using the host's default OS egress route and does not bind sockets to multiple local IP interfaces.

### 2. DKIM Signature Generation
MTA direct deliveries are signed with 2048-bit RSA key pairs:
1.  Navigate to **Mailing Configurations** -> **SMTP / Outbound Settings** -> **Direct Send Mode**.
2.  Generate your DKIM key pair to display the public key.
3.  Add the corresponding `TXT` record to your domain's DNS zone (default host prefix `polypress._domainkey`).

---

## ⚙️ Tenant-Level SMTP Relays

If outbound port 25 is blocked by your hosting provider, configure an external SMTP relay (e.g., Resend, Mailgun, Postmark, AWS SES, or SendGrid) on port 587 or 465 per tenant:
*   Configure the SMTP Host, Port, Username, Password, and TLS/SSL options.
*   Saved SMTP and IMAP hostnames are validated against loopback and cloud metadata SSRF targets (set `POLYPRESS_ALLOW_LOCAL_MAIL=true` to permit local relays such as `127.0.0.1`).
*   Non-recipient 5xx errors (such as `535` authentication failures, `554` relay denials, or unconfigured relays) fail queue items without falsely marking recipients as hard-bounced.

---

## 🛡️ Global SMTP Relay Fallback

Super Admins can define a host-wide fallback SMTP relay in **Global Host Settings -> Global SMTP Relay Fallback**:
*   If a tenant does not have its own SMTP host configured (and Direct Send is off), outbound queue emails, transactional emails (Double Opt-In confirmations, password resets), and `POST /api/developer/v1/send` fall back to this global relay.
*   When Direct Send is enabled for a tenant without a tenant-level `smtp_host`, calling `POST /api/developer/v1/send` with `"smtp_fallback": true` also routes through the global SMTP relay if direct MTA delivery fails.

---

## 🧵 Thread Allocation & Connection Pooling

Outbox queue dispatching is managed by a background worker that offloads database ticks off the FastAPI event loop and dispatches deliveries onto a bounded thread pool:
*   **External SMTP Connection Pooling**: Worker threads reuse persistent external SMTP connections keyed by relay host/port/credentials for up to 60 seconds idle (`SMTP_POOL_IDLE_SECONDS`), skipping redundant `NOOP` round-trips when a connection was used within the last 15 seconds.
*   **Global & Per-Domain Thread Caps**: Configure **Max Global Thread Pool Capacity** (default `50`, UI range up to `200`) and **Max Per-Domain Thread Cap** (default `20`, UI range up to `50`) in **Global Host Settings**, plus per-tenant **Max Sending Threads** and hourly rate limits.
*   **Lazy Template Rendering**: Campaign HTML personalization, tracking pixel injection, and HMAC click-link signing run lazily in the worker at delivery time rather than duplicating rendered HTML into every `queue_items` row at launch.

---

## 📬 Outbox Queue Controls & Safety

Manage pending and deferred dispatches via the **Outbound Email Queue** card in **Mailing Configurations**:
*   **Flush Queue**: Resets `next_attempt` to now for all pending and deferred queue items so they are picked up immediately.
*   **Purge Queue**: Clears `pending`, `sending`, and `deferred` queue items for the workspace. Optionally checks **Progress subscriber status along deferred/failed pathway** (`Active` -> `Deferred`, `Deferred` -> `Failed`). Historical `sent` and `failed` counts on campaigns are preserved.
*   **Retry All Failed** (`POST /api/tenants/my/retry-failed-logs`): Requeues retryable failed queue items in the **Recent MTA / SMTP Failures Log** back to `pending` for immediate dispatch (resetting retry/error metadata and reopening `completed`/`sent` campaigns to `sending`), while automatically skipping globally suppressed, inactive, or cancelled-campaign recipients.
