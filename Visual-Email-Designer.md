# Visual Email Designer

Build responsive, custom email templates using the drag-and-drop visual block editor or raw HTML mode, backed by a Pre-Flight Deliverability Linter.

---

## 🧱 Editor Blocks

*   **Heading**: Customize text size, alignment, padding, and color.
*   **Paragraph**: Multiline content with safe inline formatting (`<b>`, `<i>`, `<u>`, `<a>`, `<span style="...">`), font size, color, and alignment.
*   **Button**: Call-to-action button with custom label, target URL, background/text colors, and corner radius.
*   **Image**: Image URL, optional click-through `link_url`, alt text, and border-radius styling.
*   **Divider & Spacer**: Horizontal rules and vertical spacers with configurable thickness/heights.
*   **Columns**: 50-50, 70-30, or 30-70 two-column layouts.

---

## 👁️ Conditional Display Blocks

Show or hide blocks per recipient using `{% if ... %} ... {% endif %}` rules:
1.  Add a **Conditional** block to the canvas.
2.  Configure a visibility condition such as:
    *   `tag contains 'VIP'` or `tag not contains 'trial'`
    *   `company == 'ACME'` or `company != ''`
    *   `location contains 'Canada'`
3.  Choose the nested inner block (Paragraph, Heading, Button, Image, Divider, or Spacer) and customize its properties.

### Hand-Written Conditionals in Custom HTML

You can also type `{% if CONDITION %} ... {% endif %}` directly into custom HTML. Supported conditions are `tag contains '...'`, `tag not contains '...'`, `field == '...'`, `field != '...'` (for `email`, `name` or any custom field), `location contains '...'`, and a bare field name (true when the field is not empty).

*   **Nesting works to any depth** (since v1.11.3). Each `{% endif %}` closes the nearest open `{% if %}`, and when a condition is false everything inside it, including inner blocks, is removed. Before v1.11.3 nested blocks were mis-paired, so upgrade before relying on them.
*   There are no `{% else %}` or `{% elif %}` tags. For an either/or, use two blocks with opposite conditions (for example `tag contains 'VIP'` and `tag not contains 'VIP'`).
*   Unbalanced tags (an `{% if %}` without `{% endif %}`, or the reverse) are stripped from the sent email and the surrounding content stays visible. The Pre-Flight Check flags them before you send.

---

## 🔍 Pre-Flight Deliverability Linter

Click **Pre-Flight Check** in the editor toolbar—or review automatically inside the **Queue & Send** launch modal—to inspect your campaign before dispatch:
*   **Gmail 102 KB Clip Check**: Measures exact UTF-8 rendered HTML size against Gmail's 102 KB (`104,448` byte) clipping threshold.
*   **Unsubscribe Presence**: Verifies `{{unsubscribe_url}}` or an unsubscribe link exists in every variant.
*   **Link & URL Integrity**: Detects `javascript:`/`data:` links, malformed URLs, placeholder domains (`example.com`, `localhost`), insecure HTTP images, and optionally checks live HTTP reachability (`HEAD`/`GET`, SSRF-safe) via **Check Live Links**.
*   **Content & Template Syntax**: Flags empty subjects, long/all-caps subjects, missing preheaders, blocked `<script>`/`<iframe>`/`<form>` tags, missing image `alt` text, low text-to-image ratios, unbalanced `{% if %}` / `{% endif %}` blocks, and unknown merge tags.
*   **Transport Readiness**: Confirms SMTP relay or Direct Send MTA (with DKIM) and HTTPS `public_url` are configured.

---

## 🧪 Split A/B/C/D Testing

1.  Enable **Split Testing** in campaign settings and configure variants (`B`, `C`, `D`, ...) alongside main Variant `A`.
2.  Set the test audience ratio (e.g., `0.2`) and evaluation window (`ab_test_hours`).
3.  Launch the campaign: PolyPress sends the test slice, keeps the campaign active until `ab_test_hours` elapses, evaluates winning open/click rate (excluding bot/proxy prefetchers), and automatically dispatches the winning variant to the remaining audience.

---

## 📍 Click Map Visualizer & Manual Test Dispatch

*   **Click Map**: Overlays proportional click badges on your email layout inside campaign **Stats** (`sandbox="allow-same-origin"`).
*   **Send Test**: Compiles your template with mock subscriber fields and sends an immediate test email with detailed SMTP diagnostics on error.
