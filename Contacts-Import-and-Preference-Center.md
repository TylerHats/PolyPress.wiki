# Contacts Import & Preference Center

Manage subscriber lists, customize contact schema properties, perform multi-delimiter CSV imports, and provide HMAC-secured subscription preference centers.

---

## 🗂️ Subscriber Lists & Custom Schemas

Each mailing list maintains its own custom schema:
*   **Default Fields**: Email, Name, and Status.
*   **Custom Fields**: Define custom attributes (e.g., `company`, `city`, `gender`), mark fields required on embedded forms, and control form display order.

---

## 📥 Delimiter-Selectable CSV Importer

To import contacts from a CSV file:
1.  Navigate to **Subscriber Lists** -> **CSV Import**.
2.  Upload your CSV and choose the delimiter (auto-detect, Comma `,`, Semicolon `;`, Tab `\t`, or Vertical Bar `|`).
3.  Map columns to `email`, `name`, `status` (including custom mappings for `active`, `unsubscribed`, `pending`, `bounced`, and `spam`), and custom fields.
4.  PolyPress processes rows in 100-record batches and enforces the tenant's **Global Suppression List**—any contact suppressed with `hard_bounce`, `complaint`, `unsubscribe`, or `manual` retains its suppressed status instead of being re-activated.

---

## 📑 2-Stage Multi-Selection & Bulk Actions

Manage contacts and campaign records in bulk:
*   **2-Stage Selection Box**: Select all contacts on the current page, then optionally expand selection to all contacts matching the active filter.
*   **Mass Action Toolbar**: Perform bulk status updates (`active`, `unsubscribed`, `pending`, `bounced`, `spam`), add/remove tags, or delete records.

---

## 🧹 List Hygiene Resolver

Use **Clean List** in the subscriber browser to validate recipient domains before launching large campaigns:
*   Checks `active` contacts concurrently for valid `MX` or `A` DNS records while preserving suppression records.
*   Allows one-click bulk unsubscribing of contacts with dead/invalid domains.

---

## 🎛️ Subscription Preference Center

Every campaign email replaces `{{unsubscribe_url}}` with an HMAC-SHA256 signed URL (`/api/embed/unsubscribe/{subscriber_id}/{campaign_id}?sig=...`):
*   Lists the tenant mailing lists the contact is subscribed to so they can update per-list preferences or **Unsubscribe from All**.
*   Unsubscribing from all lists automatically records the email in the tenant's **Global Suppression List** (`unsubscribe`) so future campaigns and imports will not re-mail them.
*   Custom HTML success pages (`subscription_confirmed_html`, `unsubscribed_html`) are sanitized and rendered inside a strict CSP sandbox (`script-src 'none'`).
