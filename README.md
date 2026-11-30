# n8n-hubspot-utm-taxonomy-naming-convention-enforcer

Validates inbound `utm_source`, `utm_medium`, and `utm_campaign` values against a canonical YAML/JSON taxonomy, auto-normalizes casing and aliases (`LI`, `linkedin.com` -> `linkedin`), enforces naming conventions, and quarantines rogue tracking parameters before or after HubSpot CRM attribution writes.

```text
[Webhook / Schedule]
        │
        ▼
[Load Taxonomy & Config] ──► [Batch Search HubSpot?] ──► [Extract UTM Candidates]
                                                                    │
                                                                    ▼
[Audit Summary Report] ◄── [Dry-Run / Backoff Gate] ◄── [Enforce & Quarantine]
```

## Contents

- [Why This Design](#why-this-design)
- [Architecture & Node Breakdown](#architecture--node-breakdown)
- [Prerequisites & Required Scopes / Credentials](#prerequisites--required-scopes--credentials)
- [Quick Start & Staged Go-Live Steps](#quick-start--staged-go-live-steps)
- [Configuration / Environment Variables & Parameters](#configuration--environment-variables--parameters)
- [Data / Payload / Field / Assertion Reference](#data--payload--field--assertion-reference)
- [Error Handling, Rate Limits & Edge Cases](#error-handling-rate-limits--edge-cases)
- [Troubleshooting](#troubleshooting)
- [Repository Layout](#repository-layout)
- [Author](#author)
- [Disclaimer & Liability Limitation](#disclaimer--liability-limitation)
- [License](#license)

## Why This Design

Ad-hoc UTM tagging fragments attribution reports in HubSpot when campaigns or form capture scripts emit `LinkedIn`, `li`, `linkedin.com`, `Paid Social`, or unapproved query keys (`gclid_test`, `ref_promo`, `mc_eid`). This workflow decouples canonical taxonomy enforcement from individual campaign launches and protects live CRM records via explicit safety gates.

| Design Dimension | Problem in Ad-Hoc UTM Scripts | Solution in This Workflow |
| --- | --- | --- |
| **Reliability** | Unhandled HubSpot `429` rate limits or transient `5xx` errors drop attribution updates silently. | Configures `neverError: true` on HTTP nodes, evaluates response codes explicitly, and routes retryable failures through a wait-and-retry path. |
| **Idempotency** | Re-running batch sweeps or replaying webhook events duplicates or corrupts attribution values. | Deterministic slugification, alias lookup, and idempotent property overwrites produce identical normalized output on repeated runs. |
| **Safety Gates** | Direct writes to production HubSpot contacts can overwrite valid attribution or alter unexpected properties. | Defaults `DRY_RUN=true` so operators inspect before/after diffs and quarantine payloads before enabling live `PATCH` writes. |
| **Observability** | Engineers lack visibility into why campaigns fail naming checks or which rogue keys appear. | Emits a structured audit summary with `correlationId`, per-record `issues` arrays, `issueBreakdown` counters, and before/after snapshots. |
| **Schema & Data Integrity** | Mixed casing (`LI` vs `linkedin`) and rogue query parameters pollute clean reporting dimensions. | Normalizes sources/mediums/campaigns to `lowercase_snake_case`, validates source-medium pairs, and isolates non-allowlisted keys into a quarantine field. |
| **Failure Modes** | Malformed JSON in environment overrides or missing HubSpot contact IDs crash downstream nodes. | Validates `UTM_TAXONOMY_JSON` with explicit error context and routes events without a `contactId` cleanly without failing the batch. |

## Architecture & Node Breakdown

![Workflow Overview](./assets/workflow-overview.png)

### Mermaid Flow Diagram

```mermaid
flowchart LR
  A["Webhook: Inbound UTM Payload"] --> C["Code: Load Taxonomy & Config"]
  B["Schedule: Batch UTM Audit"] --> C
  C --> D{"IF: Batch Sweep vs Inbound Event"}
  D -->|Batch| E["Code: Build HubSpot Search Query"]
  E --> F["HTTP: Search HubSpot Contacts"]
  F --> G["Code: Extract UTM Candidates"]
  D -->|Webhook| G
  G --> H["Code: Enforce Taxonomy & Quarantine"]
  H --> I{"IF: Dry-Run Mode Enabled?"}
  I -->|Yes| J["Code: Simulate HubSpot Patch"]
  I -->|No| K{"IF: Has HubSpot Contact ID?"}
  K -->|Yes| L["HTTP: Patch HubSpot Contact"]
  L --> M["Code: Evaluate Patch Result"]
  M --> N{"IF: Retryable Error"}
  N -->|Yes| O["Wait: Exponential Backoff"]
  O --> P["HTTP: Retry Patch HubSpot Contact"]
  P --> Q["Code: Finalize Retry Outcome"]
  K -->|No| R["Code: Mark Event Without Contact ID"]
  J --> S["Code: Build Taxonomy Audit Report"]
  Q --> S
  M --> S
  R --> S
```

### ASCII Pipeline Diagram

```text
+-------------------------------------------------------------------+
| 1. Triggers & Ingestion                                           |
|  Webhook: Inbound UTM Payload ──┐                                 |
|                                 ├──► Code: Load Taxonomy & Config |
|  Schedule: Batch UTM Audit ─────┘                                 |
+---------------------------------+---------------------------------+
                                  |
                                  v
+-------------------------------------------------------------------+
| 2. Batch Extraction & Candidate Normalization                     |
|  IF: Batch Sweep ──► Code: Build HubSpot Search Query             |
|                         ──► HTTP: Search HubSpot Contacts         |
|  Code: Extract UTM Candidates (webhook body or CRM contact props) |
+---------------------------------+---------------------------------+
                                  |
                                  v
+-------------------------------------------------------------------+
| 3. Taxonomy Validation, Alias Resolution & Quarantine             |
|  Code: Enforce Taxonomy & Quarantine                              |
|   - Resolves aliases (LI, linkedin.com -> linkedin)               |
|   - Checks allowed source + medium pairs & campaign naming regex  |
|   - Quarantines rogue query parameters                            |
+---------------------------------+---------------------------------+
                                  |
                                  v
+-------------------------------------------------------------------+
| 4. Safety Gate, HubSpot Write & Retry Loop                        |
|  IF: Dry-Run Mode Enabled?                                        |
|   ├── true  ──► Code: Simulate HubSpot Patch (Dry-Run)            |
|   └── false ──► IF: Has HubSpot Contact ID?                       |
|                  ├── true  ──► HTTP: Patch HubSpot Contact        |
|                  │              ──► Code: Evaluate Patch Result     |
|                  │              ──► IF: Retryable (429 / 5xx)     |
|                  │                   ──► Wait -> Retry -> Finalize|
|                  └── false ──► Code: Mark Event Without Contact ID  |
+---------------------------------+---------------------------------+
                                  |
                                  v
+-------------------------------------------------------------------+
| 5. Audit Aggregation                                              |
|  Code: Build Taxonomy Audit Report                                |
+---------------------------------+---------------------------------+
```

### Stage-by-Stage Breakdown

1. **Triggers (`Webhook: Inbound UTM Payload`, `Schedule: Batch UTM Audit`):** Listens for real-time POST payloads on `/webhook/hubspot-utm-taxonomy-enforcer` and runs periodic batch sweeps every 15 minutes when activated.
2. **Config & Normalization (`Code: Load Taxonomy & Config`):** Reads runtime environment flags (`DRY_RUN`, `QUARANTINE_UNKNOWN_PARAMS`, `STRICT_CAMPAIGN_PATTERN`, retry controls, and custom HubSpot field names), parses optional `UTM_TAXONOMY_JSON`, and attaches default canonical source/medium alias maps, allowed source-medium pairs, campaign regex rules, and known click IDs.
3. **Data Fetching & Extraction (`Code: Build HubSpot Search Query`, `HTTP: Search HubSpot Contacts`, `Code: Extract UTM Candidates`):** For batch runs, queries `/crm/v3/objects/contacts/search` for recently modified contacts; for inbound webhook events, extracts UTM fields, `landingUrl` query parameters, and any extra query keys into a uniform record shape.
4. **Validation, Diffing & Quarantine (`Code: Enforce Taxonomy & Quarantine`):** Normalizes candidate fields, matches aliases against canonical `sources` and `mediums`, verifies allowed source-medium combinations and campaign naming pattern compliance, separates allowlisted/click-ID parameters from rogue keys, and builds `before`, `after`, and `hubspotUpdatePayload` objects.
5. **Safety Gate, Retries & Backoff (`IF: Dry-Run Mode Enabled?`, `Code: Simulate HubSpot Patch (Dry-Run)`, `IF: Has HubSpot Contact ID?`, `HTTP: Patch HubSpot Contact`, `Code: Evaluate Patch Result`, `IF: Retryable Error (429 / 5xx)?`, `Wait: Exponential Backoff`, `HTTP: Retry Patch HubSpot Contact`, `Code: Finalize Retry Outcome`):** Blocks live writes when `DRY_RUN=true`, patches `/crm/v3/objects/contacts/{contactId}` when live and a contact ID is present, and retries `429` or `5xx` responses after a backoff delay.
6. **Reporting (`Code: Build Taxonomy Audit Report`):** Aggregates counts for `COMPLIANT`, `PARTIAL_NORMALIZED`, `NON_COMPLIANT_QUARANTINED`, quarantined parameter records, errors, `issueBreakdown`, and per-record findings.

## Prerequisites & Required Scopes / Credentials

- **n8n Runtime:** Self-hosted or cloud n8n instance with `n8n-nodes-base.code` (v2), `n8n-nodes-base.httpRequest` (v4.2), `n8n-nodes-base.if` (v2), `n8n-nodes-base.wait` (v1.1), `n8n-nodes-base.webhook` (v2), and `n8n-nodes-base.scheduleTrigger` (v1.2).
- **HubSpot Private App Credential (`hubspotAppToken`):** Configure a credential named `YOUR_HUBSPOT_CREDENTIAL` (`YOUR_HUBSPOT_CREDENTIAL_ID`) in n8n with the following Private App scopes:
  - `crm.objects.contacts.read` (required for batch contact search and reading existing UTM properties).
  - `crm.objects.contacts.write` (required when `DRY_RUN=false` to update `utm_source`, `utm_medium`, `utm_campaign`, `utm_term`, `utm_content`, compliance status, and quarantine fields).
- **Custom HubSpot Contact Properties:** Create custom single-line or multi-line text properties on the Contact object if using the default field names:
  - `utm_taxonomy_status` (stores `COMPLIANT`, `PARTIAL_NORMALIZED`, or `NON_COMPLIANT_QUARANTINED`).
  - `utm_quarantine_log` (stores JSON metadata of quarantined rogue parameters).
- **Pre-Run Checklist:**
  - Verify `DRY_RUN=true` in `.env` or n8n environment variables before importing.
  - Test against synthetic or non-production records (such as `zzz_TEST_campaign_name` or `qa-user@example.invalid`) first.
  - Confirm `UTM_TAXONOMY_JSON` (if set) parses as valid JSON and matches your organization's naming taxonomy.

## Quick Start & Staged Go-Live Steps

### Stage 1: Import and Keep Dry-Run Enabled

1. Import `workflow.json` into n8n via **Workflows -> Import from File**.
2. Attach your HubSpot credential (`YOUR_HUBSPOT_CREDENTIAL`) to `HTTP: Search HubSpot Contacts`, `HTTP: Patch HubSpot Contact`, and `HTTP: Retry Patch HubSpot Contact`.
3. Confirm `DRY_RUN` is `true` so zero live HubSpot mutations occur during initial verification.

### Stage 2: Send a Sample Inbound Webhook Payload (Dry-Run)

Send a test POST request to your n8n test or production webhook URL:

```bash
curl -X POST "https://your-n8n-instance.example/webhook/hubspot-utm-taxonomy-enforcer" \
  -H "Content-Type: application/json" \
  -d '{
    "eventId": "evt_zzz_TEST_001",
    "contactId": "9000000001",
    "email": "zzz_TEST_lead@example.invalid",
    "landingUrl": "https://example.invalid/demo?utm_source=LI&utm_medium=Paid-Social&utm_campaign=q4_2026_enterprise_abm&rogue_aff=aff_99&gclid=test_click_id_123"
  }'
```

Inspect the output of `Code: Build Taxonomy Audit Report` to verify:
- `utm_source` normalizes from `LI` to `linkedin`.
- `utm_medium` normalizes from `Paid-Social` to `paid_social`.
- `rogue_aff` is quarantined while `gclid` is retained as a known click ID.
- `writeAction` equals `"SKIPPED_DRY_RUN"`.

### Stage 3: Enable Live Writes for Test Records, Then Full Rollout

1. Run a controlled test with `DRY_RUN=false` on a single synthetic test contact (`zzz_TEST_`).
2. Confirm the contact's properties in HubSpot match `hubspotUpdatePayload.properties` and inspect `issueBreakdown`.
3. Activate `Schedule: Batch UTM Audit` or connect live inbound webhook sources once your team approves the taxonomy rules.

## Configuration / Environment Variables & Parameters

| Variable / Parameter | Type | Default | Operational Behavior |
| --- | --- | --- | --- |
| `DRY_RUN` | boolean string | `"true"` | When `"true"`, skips live HubSpot `PATCH` calls and records `SKIPPED_DRY_RUN`. Set `"false"` to enable CRM writes. |
| `QUARANTINE_UNKNOWN_PARAMS` | boolean string | `"true"` | Isolates query parameters outside `allowedQueryParams` and `knownClickIds` into `quarantinedParams` and the quarantine property. |
| `STRICT_CAMPAIGN_PATTERN` | boolean string | `"true"` | Enforces `taxonomy.campaignRegex` (`^[a-z0-9]+(?:_[a-z0-9]+){2,7}$`) on normalized `utm_campaign` slugs. |
| `MAX_RETRIES` | number | `4` | Clamped to `0`–`8` in config loader; sets maximum retry budget reference for transient failures. |
| `RETRY_BASE_DELAY_MS` | number | `1000` | Clamped to `250` ms minimum; base delay reference used for backoff tuning. |
| `BATCH_LOOKBACK_HOURS` | number | `24` | Clamped to `1`–`720` hours; defines how far back `Code: Build HubSpot Search Query` searches modified HubSpot contacts. |
| `HUBSPOT_QUARANTINE_FIELD` | string | `"utm_quarantine_log"` | Target HubSpot contact property name storing JSON-serialized quarantined parameters. |
| `HUBSPOT_UTM_COMPLIANCE_FIELD` | string | `"utm_taxonomy_status"` | Target HubSpot contact property name storing the compliance classification status. |
| `UTM_TAXONOMY_JSON` | JSON string | built-in default | Optional JSON object overriding default `sources`, `mediums`, `allowedSourceMediumPairs`, `campaignRegex`, `allowedQueryParams`, and `knownClickIds`. |
| `SLACK_CHANNEL_NAME` | string | `"YOUR_SLACK_CHANNEL_NAME"` | Placeholder channel reference included in workflow configuration metadata. |
| `ALERT_WEBHOOK_URL` | string | `""` | Optional alert destination URL stored in workflow configuration for downstream alerting extensions. |

## Data / Payload / Field / Assertion Reference

### Inbound Webhook / Event Payload Schema

```json
{
  "eventId": "evt_zzz_TEST_101",
  "contactId": "9000000001",
  "email": "zzz_TEST_prospect@example.invalid",
  "landingUrl": "https://example.invalid/webinar?utm_source=linkedin.com&utm_medium=cpc_social&utm_campaign=2026_revops_webinar_series&utm_term=crm_ops&utm_content=hero_cta&extra_tracker=abc123",
  "extraQueryParams": {
    "legacy_tag": "old_value"
  }
}
```

### Canonical Taxonomy Structure (`UTM_TAXONOMY_JSON`)

```json
{
  "version": "1.0.0",
  "casePolicy": "lowercase_snake_case",
  "sources": {
    "linkedin": ["linkedin", "li", "linkedin.com", "www.linkedin.com", "lnkd.in"]
  },
  "mediums": {
    "paid_social": ["paid_social", "paid-social", "paidsocial", "cpc_social"],
    "organic_social": ["organic_social", "organic-social", "social"]
  },
  "allowedSourceMediumPairs": {
    "linkedin": ["paid_social", "organic_social", "referral", "display"]
  },
  "campaignRegex": "^[a-z0-9]+(?:_[a-z0-9]+){2,7}$",
  "allowedQueryParams": ["utm_source", "utm_medium", "utm_campaign", "utm_term", "utm_content", "utm_id"],
  "knownClickIds": ["gclid", "fbclid", "msclkid", "li_fat_id", "hsenc", "hsmi"]
}
```

### Compliance Statuses & Issue Codes

- `COMPLIANT`: Source and medium match canonical entries, the source-medium pair is permitted, campaign naming satisfies `campaignRegex` (when enabled), and no rogue parameters were quarantined.
- `PARTIAL_NORMALIZED`: Values were normalized or quarantined without a hard source/medium/campaign taxonomy violation (for example, missing optional/non-strict fields or quarantined parameters only).
- `NON_COMPLIANT_QUARANTINED`: One or more strict taxonomy rules failed, such as `UNKNOWN_UTM_SOURCE:<val>`, `UNKNOWN_UTM_MEDIUM:<val>`, `INVALID_SOURCE_MEDIUM_PAIR:<src>+<med>`, or `CAMPAIGN_NAMING_VIOLATION:<slug>`.

## Error Handling, Rate Limits & Edge Cases

- **HubSpot Rate Limits (`429`) and Transient Server Errors (`5xx`):** HTTP request nodes use `neverError: true` with `fullResponse: true`. `Code: Evaluate Patch Result` flags `429` and status codes `500` or higher as `retryable: true`, routing through `Wait: Exponential Backoff` and `HTTP: Retry Patch HubSpot Contact` before finalizing in `Code: Finalize Retry Outcome`.
- **Non-Retryable `4xx` Errors (`400`, `401`, `403`, `404`):** Marked `retryable: false` with an explicit error message in `Code: Evaluate Patch Result` so invalid property names or missing contact records surface in the audit report without looping.
- **Empty or Malformed Inputs:** If no incoming items exist or `landingUrl` is relative/malformed, `Code: Load Taxonomy & Config` and `Code: Enforce Taxonomy & Quarantine` handle missing values gracefully without throwing unhandled exceptions.
- **Events Without a `contactId`:** When `DRY_RUN=false` and `record.contactId` is empty, `IF: Has HubSpot Contact ID?` routes to `Code: Mark Event Without Contact ID` (`EVALUATED_NO_CONTACT_ID`) so pre-CRM tracking events can still be audited.
- **Concurrency & Rollback:** Because normalization is deterministic and writes target explicit properties (`utm_source`, `utm_medium`, `utm_campaign`, `utm_term`, `utm_content`, compliance status, and quarantine log), re-running a batch converges cleanly. To roll back unintended property changes, restore from your `before` snapshot in the audit report or revert contact property history in HubSpot.

## Troubleshooting

| Symptom | Likely Cause | Fix |
| --- | --- | --- |
| `Code: Load Taxonomy & Config` throws `Invalid UTM_TAXONOMY_JSON` | Malformed JSON string or unescaped quotes in `UTM_TAXONOMY_JSON` | Validate JSON syntax before setting the environment variable and remove trailing commas. |
| `HTTP: Search HubSpot Contacts` or `HTTP: Patch HubSpot Contact` returns `401` or `403` | Missing `crm.objects.contacts.read` or `crm.objects.contacts.write` scope or unbound credential | Update Private App scopes in HubSpot and re-select `YOUR_HUBSPOT_CREDENTIAL` in n8n. |
| `HTTP: Patch HubSpot Contact` returns `400` | `utm_taxonomy_status` or `utm_quarantine_log` does not exist on HubSpot Contact | Create the custom properties in HubSpot or set `HUBSPOT_UTM_COMPLIANCE_FIELD` and `HUBSPOT_QUARANTINE_FIELD` to existing properties. |
| Valid campaigns trigger `CAMPAIGN_NAMING_VIOLATION` | Campaign name has fewer than 3 or more than 8 underscore-delimited lowercase segments | Adjust `campaignRegex` in `UTM_TAXONOMY_JSON` or set `STRICT_CAMPAIGN_PATTERN=false`. |
| Contact attribution is not updated in HubSpot | `DRY_RUN` is still `"true"` or `contactId` is missing | Set `DRY_RUN=false` and verify the input payload includes a valid HubSpot `contactId`. |

## Repository Layout

```text
n8n-hubspot-utm-taxonomy-naming-convention-enforcer/
├── .env.example
├── .gitignore
├── CHANGELOG.md
├── DISCLAIMER.md
├── LICENSE
├── README.md
├── examples/
│   └── sample-output.md
└── workflow.json
```

## Author

**DH Robin Systems**  
- Website: [https://dhrobinsystems.com](https://dhrobinsystems.com)  
- GitHub: [https://github.com/dhrobinsystems](https://github.com/dhrobinsystems)  
- LinkedIn: [https://linkedin.com/in/dhrobin](https://linkedin.com/in/dhrobin)  
- Portfolio: [https://behance.net/dhrobinsystems](https://behance.net/dhrobinsystems)  
- Contact: [robin@dhrobinsystems.com](mailto:robin@dhrobinsystems.com)

## ⚠️ Disclaimer & Liability Limitation

Use at your own risk. The code, workflows, and scripts provided in this repository (`n8n-hubspot-utm-taxonomy-naming-convention-enforcer`) are for educational and architectural demonstration purposes.

- **No Liability:** The author and dhRobin Systems assume no responsibility or liability for any direct, indirect, incidental, or consequential damages resulting from the use, misuse, or deployment of these scripts and workflows.
- **CRM Data, Lead Routing & Alerting Risks:** CRM automation carries inherent risks. Misconfigured filters, incorrect property mappings, bad API calls, or aggressive polling can produce wrong SLA alerts, reassign lead ownership to the wrong people, overwrite CRM data, exhaust API rate limits, flood Slack channels, or cause leads to be missed or mis-routed. Always verify write/mutation behavior and test safely before running against live records.
- **User Responsibility:** You are solely responsible for compliance with applicable laws, regulations, and contracts, including data-protection and privacy rules (such as GDPR, CCPA, and CASL), employment and workplace-monitoring rules that may apply to rep-level performance reporting, API rate limits, and the terms of service of HubSpot, Slack, n8n, and any other provider you connect. You are also solely responsible for proper testing in a safe/staging environment before connecting any scripts to production environments, live CRM data, or live notification channels.

Full text: [DISCLAIMER.md](DISCLAIMER.md) · Licensed under the MIT License.

## License

MIT © 2026 dhRobin Systems · Provided as-is, see the disclaimer.
