# Developer REST API & Webhooks

Integrate PolyPress with external applications using the tenant-scoped Developer REST API and durable, replay-resistant HMAC-SHA256 webhooks.

---

## 🔑 Authentication

Authenticate v1 REST API requests by passing your tenant API key in the `X-PolyPress-Key` HTTP header:

```http
X-PolyPress-Key: pp_live_your_api_key_here
```

Tenant administrators can create and revoke API keys inside **Mailing Configurations -> Developer Console**.

---

## 🛰️ REST API Endpoints

### 1. Add / Update Subscriber
Add or update a contact in a tenant mailing list. Globally suppressed contacts (`hard_bounce`, `complaint`, `unsubscribe`, or `manual`) retain their suppressed status (`bounced` / `spam` / `unsubscribed`) and are not reactivated.

*   **Endpoint**: `POST /api/developer/v1/subscribers`
*   **Headers**:
    *   `X-PolyPress-Key: pp_live_...`
    *   `Content-Type: application/json`
*   **Request Body**:
    ```json
    {
      "list_id": 1,
      "email": "subscriber@domain.com",
      "name": "Jane Doe",
      "custom_data": {
        "city": "Boston",
        "company": "ACME Corp"
      },
      "source_tag": "API Integration"
    }
    ```
*   **Response (`200 OK`)**:
    ```json
    {
      "id": 42,
      "status": "active",
      "detail": "Subscriber added successfully via Developer API. Verification sent if required."
    }
    ```

### 2. Transactional Direct Send Email
Send a transactional email immediately, bypassing the campaign outbox queue. Requests to addresses on the tenant's global suppression list are rejected with `400 Bad Request`. When the tenant's `smtp_host` is unset, SMTP delivery (when Direct Send is off, or when Direct Send fails with `"smtp_fallback": true`) automatically falls back to the configured **Global SMTP Relay Fallback**.

*   **Endpoint**: `POST /api/developer/v1/send`
*   **Headers**:
    *   `X-PolyPress-Key: pp_live_...`
    *   `Content-Type: application/json`
*   **Request Body**:
    ```json
    {
      "to_email": "recipient@domain.com",
      "subject": "Direct Notification",
      "body_html": "<p>Hello, this is an instant notification sent via PolyPress.</p>",
      "smtp_fallback": true
    }
    ```
*   **Response (`200 OK`)**:
    ```json
    {
      "status": "success",
      "detail": "Email dispatched successfully",
      "campaign_id": 15
    }
    ```

---

## ⚡ Durable Webhooks & Replay-Resistant Signatures

Outbound webhooks are persisted in the `webhook_deliveries` table and delivered asynchronously with up to 6 attempts using exponential backoff (`15s`, `60s`, `5m`, `30m`, `2h`) on network errors, `408`/`425`/`429`, or `5xx` responses. Non-retryable `4xx` responses mark the delivery `dead`.

### Delivery Inspection & Manual Retry (SPA / Admin)
*   `GET /api/developer/webhooks/deliveries` — List recent webhook deliveries and attempt diagnostics.
*   `POST /api/developer/webhooks/deliveries/{delivery_id}/retry` — Reset a failed/dead delivery for immediate retry.

### Request Headers
Every outbound webhook POST request includes:
*   `X-PolyPress-Delivery-Id`: Unique UUID for idempotency / deduplication.
*   `X-PolyPress-Timestamp`: Unix epoch seconds string at dispatch time.
*   `X-PolyPress-Signature-256`: Replay-resistant signature formatted as `t=<timestamp>,v1=<hex>`, computed over `<timestamp>.<delivery_id>.<raw_body>`.
*   `X-PolyPress-Signature`: Legacy hex HMAC-SHA256 over `<raw_body>` (retained for backward compatibility).
*   `X-PolyPress-Event`: Canonical event name.
*   `Content-Type: application/json`

### Supported Events
*   `subscriber.subscribe` — Contact added via embed form or API.
*   `subscriber.active` — Contact confirmed double opt-in.
*   `subscriber.unsubscribe` — Contact unsubscribed via preference center / one-click unsubscribe.
*   `subscriber.bounce` — Permanent recipient bounce (SMTP/MX, IMAP DSN, or inbound webhook).
*   `subscriber.complaint` — Spam complaint (ARF feedback loop or inbound webhook).
*   `email.sent` — Outbound email accepted by relay/MX.
*   `email.deferred` — Transient error; item scheduled for retry.
*   `email.failed` — Non-recipient permanent failure (e.g., `535` auth failure, `554` relay error).
*   `email.open` — Open tracking pixel hit.
*   `email.click` — Tracked link click.

### Signature Verification (Node.js/Express)
Always compute the HMAC against the **raw request body** (`express.raw({ type: 'application/json' })`), not re-serialized `JSON.stringify(req.body)`:

```javascript
const crypto = require('crypto');

app.post('/webhook-receiver', express.raw({ type: 'application/json' }), (req, res) => {
    const sigHeader = req.headers['x-polypress-signature-256'] || '';
    const timestamp = req.headers['x-polypress-timestamp'] || '';
    const deliveryId = req.headers['x-polypress-delivery-id'] || '';
    const secret = 'your_webhook_secret';

    const parts = Object.fromEntries(sigHeader.split(',').map(p => p.split('=')));
    if (!parts.t || !parts.v1 || parts.t !== timestamp) {
        return res.status(401).send('Missing signature metadata');
    }
    if (Math.abs(Math.floor(Date.now() / 1000) - Number(parts.t)) > 300) {
        return res.status(401).send('Timestamp outside 5-minute replay window');
    }

    const rawBody = req.body.toString('utf8');
    const expected = crypto
        .createHmac('sha256', secret)
        .update(`${parts.t}.${deliveryId}.${rawBody}`)
        .digest('hex');

    if (expected.length !== parts.v1.length ||
        !crypto.timingSafeEqual(Buffer.from(expected, 'hex'), Buffer.from(parts.v1, 'hex'))) {
        return res.status(401).send('Signature mismatch');
    }

    const payload = JSON.parse(rawBody);
    console.log('Verified Webhook Event:', payload.event, deliveryId);
    res.sendStatus(200);
});
```
