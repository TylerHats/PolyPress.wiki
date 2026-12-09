# Welcome to the PolyPress Wiki

**PolyPress** is a premium, self-hosted, multitenant email newsletter management system. Designed to replace commercial newsletter tools, it offers strong data privacy, white-labeling capabilities, OIDC authorization, and flexible sending profiles (external SMTP relays or an internal direct-sending MTA).

---

## 📖 Table of Contents

*   [**Installation & Setup**](Installation-and-Setup) — Run bootstrap installer, deploy via Docker/Portainer, environment variables, first-run wizard.
*   [**Architecture & Security**](Architecture-and-Security) — Multitenancy, OIDC, encryption at rest, HttpOnly cookies, SSRF/XSS protections, backups API.
*   [**Outbound Transports & MTA**](Outbound-Transports-and-MTA) — Direct MTA (Direct Send), global fallback SMTP relay, connection pooling, and per-tenant thread limits.
*   [**Bounce & Complaint Handling**](Bounce-and-Complaint-Handling) — VERP-signed IMAP bounce scanning, incoming webhooks, and tenant-wide global suppression list.
*   [**Contacts Import & Preference Center**](Contacts-Import-and-Preference-Center) — Custom schemas, multi-delimiter CSV imports, suppression checks, and preference center forms.
*   [**Visual Email Designer**](Visual-Email-Designer) — Responsive block templates, conditional display blocks, A/B/C/D split testing, and pre-flight deliverability linter.
*   [**Marketing Automations**](Marketing-Automations) — Visual automation flow builder with delay intervals and conditional branches.
*   [**Developer REST API & Webhooks**](Developer-REST-API-and-Webhooks) — Syncing subscribers, direct sending, durable webhook retries, and replay-resistant HMAC signatures.

---

## 🛠️ High-Level System Architecture

```mermaid
graph TD
    UI[HTML5 + Alpine.js SPA] -->|API & Tracking| API[FastAPI Web Server]
    API --> DB[(SQLite Database)]
    Worker[Background Queue Worker] --> DB
    Worker -->|SMTP / Direct MTA| Internet[Recipients / External SMTP]
    IMAPWorker[IMAP Bounce Worker] -->|Poll Bounces| Mailbox[Bounce Mailbox]
    Mailbox --> IMAPWorker
    IMAPWorker --> DB
```
