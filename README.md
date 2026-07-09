# ConnectorX

**Dynamic, no-code, multi-vendor external API integration framework for Frappe / ERPNext.**

Trigger any REST API from any DocType — on field change, button click (toolbar
or inline next to a field), document event, list-view bulk action, or Web
Form event — with role-based show/hide, no-code conditions, dynamic
field-mapping (set value / set read-only / track status), full audit
logging, reporting + dashboard, and built-in subscription/token metering for
commercial (Frappe Marketplace) distribution.

Built to onboard SurePass, FRSLab/AtlasKYC, Transbank, and any future vendor
as **configuration, not code**.

---

## 1. Compatibility

| Frappe version | Status | Notes |
|---|---|---|
| v14.x | ✅ Supported | legacy Workspace `links`/`charts` block format used |
| v15.x | ✅ Supported | new Workspace `content` JSON block format used |
| v16.x | ✅ Supported | same Workspace format as v15; see `connectorx/compat.py` for any future divergence |

Version is detected automatically at install time (`connectorx/compat.py:workspace_fixture_path()`); nothing to configure manually.

---

## 2. Installation

```bash
bench get-app connectorx https://github.com/yourorg/connectorx.git
bench --site your-site install-app connectorx
bench --site your-site migrate
```

This creates:
- the `API Connector Admin` role
- an empty `API License` singleton (Free plan, 500 calls/month) — set your license key under **ConnectorX → API License**
- the ConnectorX Workspace, in the format matching your Frappe version

---

## 3. Core concepts

| DocType | Purpose |
|---|---|
| **API Vendor** | One record per vendor (SurePass, FRSLab, Transbank, ...). Base URL + encrypted auth secret. |
| **API Endpoint** | One record per operation (Verify PAN, Verify GSTIN, AML Search, ...). Request template + response mapping. |
| **API Field Mapping** | Child table: doctype field ↔ payload key, with read-only / status-tracking / masking flags. |
| **API Trigger** | The control center: *when* it fires (field change / button / doc event / Web Form lifecycle), *where* the button renders (toolbar or inline next to a field), *who* can run it (roles / user permission), and *what* condition must be true. |
| **API Trigger Condition** | No-code row-based condition builder used by API Trigger. |
| **API Call Log** | Every call, masked per field-mapping config, for audit + reporting. |
| **API License** | Plan, expiry, monthly quota, token balance — the commercial gate. |
| **API Usage Counter** | Monthly call/token counters, auto-rotated. |

---

## 4. Onboarding a new vendor (no code)

1. **ConnectorX → API Vendor → New**
   Fill base URL, auth type, paste the secret once (stored encrypted, never shown again in plaintext).
2. **API Endpoint → New**, one per operation:
   - `request_template`: Jinja, e.g. `{"id_number": "{{ doc.pan_number }}"}`
   - `output_mapping`: map response JSON paths to doctype fields, mark ones that should lock the field or update a status field
   - set `token_cost` if you want this specific call to consume more than 1 token from quota
3. **API Trigger → New**:
   - pick `reference_doctype`, `context` (Form View / List View / Web Form)
   - pick `trigger_on` (see table below)
   - set `allowed_roles`, `conditions`, confirm dialog, etc.
4. Save. It's live immediately — no bench restart, no code deploy.

### `trigger_on` options by context

| Context | Available `trigger_on` values |
|---|---|
| Form View | Field Change, Button Click (Toolbar **or Inline next to a field**), Document Event (`validate`/`before_save`/`on_update`/`on_submit`) |
| List View | Field Change *(bulk, per selected row)*, Button Click *(adds a bulk action menu item)* |
| Web Form | Field Change, Button Click, **On Load, Before Save, After Save, On Submit** |

### Placing a button inline next to a specific field
Set `placement = Inline (next to a field)` and `insert_after_field = <fieldname>`.
ConnectorX auto-creates (and auto-removes on trigger delete) a Custom Field
of type **Button** at that position — the click is bound the same way any
other field trigger is, nothing manual required.

### Worked example — SurePass PAN
```
API Vendor:    SurePass | https://kyc-api.surepass.app | Bearer | <secret>
API Endpoint:  Verify PAN | POST /api/v1/pan/pan-comprehensive
               request_template: {"id_number": "{{ doc.pan_number }}"}
               output_mapping: full_name -> pan_holder_name (read only), status -> pan_verification_status (tracked)
API Trigger:   Customer | Form View | Field Change on pan_number
               condition: pan_number is set AND pan_verification_status != Success
               allowed_roles: KYC Officer
```

### Worked example — FRSLab GSTIN, inline button
```
API Trigger:   Supplier | Form View | Button Click
               placement: Inline (next to a field), insert_after_field: gstin
               label: "Verify GSTIN"
               confirm_before_run: yes
```

---

## 5. Global, config-driven behavior

- **No per-doctype code.** `connectorx/hooks.py` registers `doc_events` against `"*"` (every doctype) and one client-side script (`api_trigger_client.js`) binds via `frappe.ui.form.on("*", {refresh...})`. Every form of every doctype asks the server "what triggers apply to me" on load.
- **Caching + invalidation ("replicate the change").** Trigger lists are cached per `(doctype, context, web_form, role-set)` for 5 minutes. Any save/delete of an `API Trigger` immediately busts the cache for that doctype (`on_trigger_config_changed` / `on_trigger_config_removed` in `api_engine.py`) and re-syncs (or removes) the inline Custom Field — so updates and removals propagate everywhere the trigger is used without a bench restart.
- **Environment promotion.** `API Vendor`, `API Endpoint`, and active `API Trigger` records are declared as `fixtures` in `hooks.py`, so `bench export-fixtures` / `bench import-fixtures` (or a `bench migrate` on a site with the fixture JSON committed) replicates your whole configuration from dev → staging → prod.

---

## 6. Reporting & Dashboard

- **API Call Report** (Script Report) — filterable by status, doctype, trigger, user, date range; joins through to vendor/endpoint.
- **Dashboard Charts** — "API Calls by Status" (daily success/failed/timeout) and "API Calls by Vendor".
- **Workspace** — "ConnectorX" workspace ships both charts plus quick links to every doctype above, grouped into Setup / Monitoring / Licensing cards.

---

## 7. Subscription & token-based licensing (for marketplace distribution)

`API License` (Single doctype) holds `license_key`, `plan` (Free/Pro/Enterprise), `valid_upto`, `max_monthly_calls`, `token_balance`.

- A daily scheduler job (`licensing.validate_license_daily`) revalidates the key against your license server (`LICENSE_SERVER_URL` in `connectorx/connectorx/licensing.py` — point this at your own endpoint before publishing) and updates plan/expiry/quota. It fails soft (keeps last-known state) if the license server is unreachable.
- Every vendor call goes through `licensing.check_and_consume_quota()` before the HTTP request fires: Free-plan sites are capped at `max_monthly_calls`; once exceeded, overage is drawn from `token_balance` (top-up tokens however you sell them — Razorpay/Stripe webhook incrementing the field is the common pattern) or blocked with an upgrade message.
- `API Endpoint.token_cost` lets you price expensive vendor calls (e.g. AML Search) higher than cheap ones (e.g. PAN format check).
- `API Usage Counter` gives you a per-month audit trail independent of `API Call Log`, useful for billing reconciliation.

**Before publishing to Frappe Marketplace:** replace `LICENSE_SERVER_URL`, decide your actual plan tiers/pricing, and review `app_license` in `hooks.py`.

---

## 8. Security

- Vendor secrets live **only** in `API Vendor.auth_secret` (Frappe `Password` fieldtype, encrypted at rest, never returned to the browser).
- PII fields (PAN, Aadhaar, GSTIN, etc.) can be flagged `mask_in_log` on their `API Field Mapping` row so `API Call Log` never stores plaintext PII.
- `scripts/check_no_secrets.py` runs as a pre-commit hook to catch anyone accidentally hardcoding a bearer token or basic-auth string in code again.

---

## 9. Development

```bash
pre-commit install
bench start
```

CI (`.github/workflows/ci.yml`) runs the full test suite against Frappe `version-14`, `version-15`, and `version-16` on every push/PR.

---

## 10. Project structure

```
connectorx/
├── connectorx/
│   ├── hooks.py                  global doc_events, scheduler, assets
│   ├── compat.py                 v14/v15/v16 shims
│   ├── setup/install.py          after_install / before_uninstall
│   └── connectorx/                        <- Frappe module "ConnectorX"
│       ├── api_engine.py         execution engine, caching, inline-button sync
│       ├── licensing.py          subscription/token metering
│       ├── doctype/              API Vendor, API Endpoint, API Field Mapping,
│       │                          API Trigger, API Trigger Condition,
│       │                          API Call Log, API License, API Usage Counter
│       ├── report/api_call_report/
│       ├── dashboard_chart/
│       └── workspace/connectorx/ (v14 + v15plus JSON variants)
├── public/js/
│   ├── api_trigger_client.js     Form View + List View
│   └── api_trigger_web_form.js   Web Form
├── .pre-commit-config.yaml
├── .github/workflows/ci.yml
└── pyproject.toml
```
