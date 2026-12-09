# Installation & Setup

Before running PolyPress, verify your server meets the minimal hardware, networking, and reverse-proxy requirements.

---

## 📋 System Requirements

### 1. Hardware
PolyPress uses lightweight SQLite storage (`polypress.db` and `polypress_history.db`):
*   **Processor**: 1 CPU core.
*   **Memory (RAM)**: 512 MB minimum (1 GB recommended).
*   **Disk Space**: Less than 100 MB for base application files, plus storage for subscriber lists and backups.

### 2. Networking & Ports
*   **Dashboard Console (Port 8000)**: FastAPI / Uvicorn listening port.
*   **Let's Encrypt SSL (Port 80)**: Publicly reachable only if using the built-in ACME certificate generator instead of an external reverse proxy.
*   **Outbound MTA (Port 25)**: Required only for **Direct Send Mode**. If port 25 is blocked by your provider, use an external SMTP relay on port 587 or 465.

---

## 🛠️ Deploying PolyPress

### 1. Automated Installation (Debian/Ubuntu)
Run the bootstrap installer to create a virtual environment, install dependencies, and optionally register a `polypress.service` systemd unit:

```bash
./install.sh
```

To run Uvicorn manually behind a local reverse proxy (only trusting loopback proxy headers by default):
```bash
source venv/bin/activate
cd backend
uvicorn main:app --host 0.0.0.0 --port 8000 --proxy-headers --forwarded-allow-ips=127.0.0.1,::1
```

> [!IMPORTANT]
> Never set `--forwarded-allow-ips=*` when PolyPress is directly reachable without a strict firewall, as untrusted clients can spoof `X-Forwarded-For` / `X-Forwarded-Proto`.

### 2. Docker & Docker Compose (Recommended)
```bash
docker compose up -d
```

The container image runs as the unprivileged `polypress` user (`UID 1000`) and defaults to `FORWARDED_ALLOW_IPS="127.0.0.1,::1"`. Ensure bind-mounted host directories are writable by UID `1000`:
```bash
mkdir -p data backups certs branding && chown -R 1000:1000 data backups certs branding
```

### 3. Important Environment Variables
*   `POLYPRESS_MASTER_KEY` — Master encryption key (or comma-separated keys for rotation) used to encrypt stored secrets at rest. Defaults to an auto-generated `0o600` `.polypress_master.key` file next to the database.
*   `JWT_SECRET_KEY` — Secret key for session JWTs, HMAC URL signatures, and VERP bounce tokens. Defaults to `.polypress_secret`.
*   `FORWARDED_ALLOW_IPS` — Comma-separated trusted reverse proxy IPs/CIDRs (defaults to `127.0.0.1,::1`; set your Docker bridge proxy IP/subnet if terminating TLS in another container).
*   `CORS_ALLOW_ORIGINS` — Comma-separated allowed origins when cross-origin browser requests are required.
*   `POLYPRESS_ALLOW_LOCAL_MAIL=true` — Permit loopback SMTP/IMAP relay hosts (`127.0.0.1` / `::1`).
*   `POLYPRESS_ALLOW_PRIVATE_WEBHOOKS=true` — Permit RFC 1918 / loopback targets for outbound webhooks and external backup URLs.
*   `POLYPRESS_ALLOW_PRIVATE_MX=true` — Permit private/loopback MX targets in Direct Send mode (off by default).

---

## 🧙 First-Open Onboarding Setup Wizard
Open `http://localhost:8000` in your browser to complete initial onboarding:
1.  **Branding Name & Primary Tenant**: Configure your app name and workspace.
2.  **Super Admin Credentials**: Create the initial local super-admin account.
3.  **Email Transports & Bounce Mailbox**: Configure Direct Send + DKIM or an external SMTP relay, and optional IMAP bounce scanning.
