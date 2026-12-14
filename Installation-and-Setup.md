# Installation & Setup

Before running PolyPress, verify your server meets the minimal hardware, networking, and reverse-proxy requirements.

---

## 📋 System Requirements

### 1. Hardware & Software
PolyPress uses lightweight SQLite storage (`polypress.db` and `polypress_history.db`):
*   **Processor**: 1 CPU core.
*   **Memory (RAM)**: 512 MB minimum (1 GB recommended).
*   **Disk Space**: Less than 100 MB for base application files, plus storage for subscriber lists and backups.
*   **Python (Bare-Metal Installs)**: Version **3.11 or higher** (the pinned FastAPI, Uvicorn, and SQLAlchemy dependencies require Python 3.11+; the official Docker image ships Python 3.14).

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

Official multi-arch images (`linux/amd64` and `linux/arm64`) are published to both **Docker Hub** (`tylerhats/polypress`) and **GitHub Container Registry** (`ghcr.io/tylerhats/polypress`) with identical tags:
*   `:vX.Y.Z` — exact release (pre-releases only receive their exact version tag)
*   `:vX.Y` and `:vX` — track the latest patch / minor release
*   `:latest` — latest stable release

The container image defaults to `FORWARDED_ALLOW_IPS="127.0.0.1,::1,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16"` so reverse proxies on Docker bridge or LAN subnets forward client IPs and HTTPS scheme cleanly. At startup, the container entrypoint automatically migrates ownership on `/app/data`, `/app/backups`, `/app/certs`, and `/app/branding` from older root-owned upgrades and drops privileges via `su-exec` to the unprivileged `polypress` user (`UID 1000`). If explicitly running with `--user 1000:1000`, pre-create host bind mounts owned by UID `1000`:
```bash
mkdir -p data backups certs branding && chown -R 1000:1000 data backups certs branding
```

### 3. Important Environment Variables
*   `POLYPRESS_MASTER_KEY` — Master encryption key (or comma-separated keys for rotation) used to encrypt stored secrets at rest. Defaults to an auto-generated `0o600` `.polypress_master.key` file next to the database.
*   `JWT_SECRET_KEY` — Secret key for session JWTs, HMAC URL signatures, and VERP bounce tokens. Defaults to `.polypress_secret`.
*   `FORWARDED_ALLOW_IPS` — Comma-separated trusted reverse proxy IPs/CIDRs (defaults in Docker to `127.0.0.1,::1,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16`).
*   `CORS_ALLOW_ORIGINS` — Comma-separated allowed origins when cross-origin browser requests are required.
*   `POLYPRESS_ALLOW_LOCAL_MAIL=true` — Permit loopback SMTP/IMAP relay hosts (`127.0.0.1` / `::1`).
*   `POLYPRESS_ALLOW_PRIVATE_WEBHOOKS=true` — Permit RFC 1918 / loopback targets for outbound webhooks and external backup URLs.
*   `POLYPRESS_ALLOW_PRIVATE_MX=true` — Permit private/loopback MX targets in Direct Send mode (off by default).
*   `DATABASE_URL` — SQLAlchemy URL of the main database (default `sqlite:///<backend dir>/polypress.db`; `sqlite:////app/data/polypress.db` in the bundled `docker-compose.yml`).
*   `HISTORY_DATABASE_URL` — SQLAlchemy URL of the separate analytics history database (`historical_metrics`). Defaults to `polypress_history.db` next to the main SQLite database. Backups include this file and restores write it back to the path this variable resolves to, so keep it on a persistent volume and set it identically on restore targets.
*   `POLYPRESS_MAX_BACKUP_MB` — Maximum size in MB of a backup `.zip` accepted by the restore upload endpoint (default `512`). Larger uploads are rejected with HTTP 413.
*   `POLYPRESS_OIDC_REQUIRE_EMAIL_VERIFIED` — **Security-relevant.** `true`/`1`/`yes` rejects OIDC logins unless the provider's userinfo contains `email_verified: true`; `false`/`0`/`no` disables the check; unset defers to the **Require Verified Email Claim** toggle in Global Host Settings (off by default). The variable always overrides the toggle. PolyPress maps OIDC logins to users **by email address**, so without enforcement an unverified/self-asserted email at your identity provider can be used to sign in as an existing user or to bypass the allowed-domain list. Recommended `true` unless your provider is a closed, admin-managed directory. See [Architecture & Security](Architecture-and-Security#multitenancy--global-oidc-single-sign-on-sso).

---

## 🧙 First-Open Onboarding Setup Wizard
Open `http://localhost:8000` in your browser to complete initial onboarding:
1.  **Branding Name & Primary Tenant**: Configure your app name and workspace.
2.  **Super Admin Credentials**: Create the initial local super-admin account.
3.  **Email Transports & Bounce Mailbox**: Configure Direct Send + DKIM or an external SMTP relay, and optional IMAP bounce scanning.
