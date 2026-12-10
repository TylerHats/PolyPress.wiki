# Architecture & Security

PolyPress is built around a multitenant workspace model backed by dual SQLite databases, Fernet encryption at rest, HttpOnly session authentication, and defense-in-depth protections against SSRF, XSS, and cross-tenant IDOR.

---

## 🗄️ Database & Storage Engine

PolyPress stores data in two SQLite databases configured in WAL mode (`backend/polypress.db` and `backend/polypress_history.db` on bare-metal installs, or `/app/data/polypress.db` and `/app/data/polypress_history.db` in Docker):
*   `polypress.db`: Houses tenants, users, lists, subscribers, global suppressions, campaigns, outbox `queue_items`, real-time `tracking_logs`, automations, and durable `webhook_deliveries`.
*   `polypress_history.db`: Stores periodic `HistoricalMetric` time-series snapshots for growth and trend charts.

### Schema Reconciliation
Upon startup, `init_db()` validates `schema_version`, adds any missing columns and performance indexes cleanly, encrypts any legacy plaintext secrets in place, and seeds schema-level backfills without losing existing data.

---

## 🔐 Encryption at Rest

Sensitive credentials are transparently encrypted using Fernet (`enc:v1:...` envelopes) via SQLAlchemy `TypeDecorator` columns (`EncryptedString` / `EncryptedText`):
*   Tenant SMTP/IMAP passwords, 2048-bit RSA DKIM private keys, and bounce webhook tokens.
*   Global OIDC client secrets, global fallback SMTP passwords, backup API pull tokens, and external backup `Authorization` headers.
*   User TOTP 2FA secrets and outbound webhook signing secrets.

The encryption key is read from `POLYPRESS_MASTER_KEY` (supports comma-separated keys for seamless rotation via `MultiFernet`) or auto-generated with `0o600` permissions at `.polypress_master.key` next to the database. Because backup ZIP archives contain the encrypted database but **not** `.polypress_master.key`, keep a separate copy of your master key for disaster recovery.

---

## 🛡️ Session Auth, XSS & Cross-Tenant Protections

*   **HttpOnly Cookie Authentication + CSRF Protection**: Web logins, 2FA verification, and OIDC callbacks issue an `HttpOnly`, `SameSite=Lax` `polypress_session` cookie (rather than storing JWTs in `localStorage`) and require the `X-Requested-With: PolyPress-SPA` header on cookie-authenticated state-changing requests.
*   **Stored XSS Prevention**: Visual Email Designer block previews sanitize inline markup via strict DOM allowlisting, campaign previews render inside sandboxed iframes (`sandbox=""`) with restrictive `Content-Security-Policy`, and custom confirmation/unsubscribe HTML pages are sanitized server-side and served under `sandbox; script-src 'none'`.
*   **SSRF Protections**: Outbound webhook URLs, external backup push URLs, saved SMTP/IMAP hosts, and direct-MTA MX lookups validate resolved IPs against loopback, private, CGNAT, and cloud metadata (`169.254.169.254`) ranges.
*   **Tenant Isolation & Signed Links**: Tracking pixels, click redirects, automation flows, and preference center links enforce `campaign.tenant_id == subscriber.tenant_id` checks and HMAC-SHA256 URL signatures.
*   **Schema Mismatch Recovery Hardening**: `/api/admin/update/bypass-schema-check` is active only during an actual schema mismatch, is rate-limited per IP and email, returns uniform errors, and enforces TOTP 2FA verification when enabled on the super-admin account.

---

## 🛡️ Automated Bot & Security Scanner Protection Engine

PolyPress includes an automated bot detection engine (`is_bot_or_proxy`) to protect campaign metrics:
*   **Signature & Proxy Scanner**: Detects automated security scanners (Proofpoint, Mimecast, Barracuda, Cisco, TrendMicro, Zscaler, Sophos) and cloud prefetchers (Google Image Proxy, Yahoo Proxy, Outlook 365, Apple MPP, curl, python).
*   **Metrics Protection**: Requests matching bot signatures log `is_bot=True` in `tracking_logs` without incrementing campaign `open_count`, `click_count`, or subscriber open stats.
*   **Redirect Integrity**: Preserves standard HTTP 302 redirects so legitimate human subscribers reach link destinations without disruption.

---

## 🏢 Multitenancy & Global OIDC Single Sign-On (SSO)

You can delegate authentication to any OpenID Connect (OIDC) provider (such as Authentik, Keycloak, or Okta):
1.  Navigate to **Global Host Settings**.
2.  Enable OIDC login and configure provider credentials (Issuer URI, Client ID, Client Secret, and Redirect URL).
3.  Define custom claim mappings for roles and tenant workspaces, allowed email domains, and optional `email_verified` claim enforcement.

> **Security note — email is the identity key.** OIDC logins are matched to PolyPress users by (case-insensitive) email address, and unknown emails can auto-provision a user/tenant from their domain. If your identity provider allows self-registration or lets users change their email without verification, turn on **Require Verified Email Claim** in Global Host Settings or set `POLYPRESS_OIDC_REQUIRE_EMAIL_VERIFIED=true` (the environment variable overrides the toggle). When enforced, your provider's **userinfo** response must include `email_verified: true`; a missing claim counts as unverified and the login is refused (`error=email_not_verified`). The setting is **off by default**. Combine it with the allowed-domains list for defence in depth.

---

## 💾 Backups, Security, and API Tokens

PolyPress generates portable ZIP archives containing `polypress.db`, `polypress_history.db`, and `branding/` assets. Programmatic pulls accept either the `X-PolyPress-Backup-Token` header or the `token` query parameter:

```bash
curl -L -H 'X-PolyPress-Backup-Token: pp_backup_tok_xyz123' \
  'https://yourdomain.com/api/admin/backups/export' \
  -o polypress_backup.zip
```
