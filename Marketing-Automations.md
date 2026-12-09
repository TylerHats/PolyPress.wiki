# Marketing Automations

Automate multi-step subscriber journeys using the visual flow builder with list-join triggers, wait delays, conditional branches, and tenant-isolated email actions.

---

## 🚦 Automation Node Types

### 1. Trigger Node (`trigger`)
*   **List Join**: Triggers when an active subscriber joins one or more configured mailing lists (`list_ids`), or **Any Mailing List** (`any_list: true`).
*   Triggered automatically on list signup forms, double opt-in confirmation, CSV imports, manual contact additions, and Developer API subscriber additions.

### 2. Action Node (`action_send_email`)
*   Select a campaign template within the same tenant workspace to enqueue for the subscriber.
*   Enforces tenant ownership validation at save time and worker execution time, and skips subscribers on the tenant's **Global Suppression List**.
*   Enqueues items lazily (`body_html` personalized in the sending worker at dispatch time).

### 3. Delay Node (`delay`)
*   Pause the subscriber's journey for a configured number of `minutes`, `hours`, or `days` before advancing.

### 4. Condition / IF-ELSE Branch Node (`condition`)
*   Evaluates subscriber properties (`email`, `name`, `status`, `tags`, `location`, `last_open_days`, `opens_count`, or custom fields) with `AND`/`OR` logic.
*   Routes contacts into `true_nodes` or `false_nodes` and optionally rejoins the parent sequence via `true_continue` / `false_continue`.
