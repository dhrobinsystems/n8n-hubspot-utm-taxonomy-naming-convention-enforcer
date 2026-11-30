```markdown
# Disclaimer & Liability Limitation

## Educational & Architectural Demonstration Notice

The workflows, scripts, configuration templates, and documentation in **`n8n-hubspot-utm-taxonomy-naming-convention-enforcer`** are provided for educational and architectural demonstration purposes only. They are provided **"AS IS"**, without warranty of any kind, express or implied, including but not limited to warranties of merchantability, fitness for a particular purpose, accuracy, completeness, or non-infringement.

## No Liability

The author and **dhRobin Systems** assume no responsibility or liability for any direct, indirect, incidental, special, exemplary, or consequential damages—including, without limitation, loss of revenue, loss of attribution or analytics data, CRM record corruption, workflow downtime, API billing or rate-limit overages, or reputational harm—arising out of or in connection with the use, inability to use, modification, misuse, or deployment of the materials in this repository.

## CRM Data, Attribution, Lead Routing & Alerting Risks

Marketing operations and CRM automation involve inherent operational risks:

- **Attribution & Property Overwrites:** Normalizing or writing UTM fields (`utm_source`, `utm_medium`, `utm_campaign`, `utm_term`, `utm_content`, compliance fields, or quarantine fields) can overwrite historical or manually curated values if mappings or alias tables are misconfigured.
- **Campaign & Reporting Side Effects:** Strict naming rules, source-medium pair checks, or quarantine rules may flag legitimate edge-case traffic or alter downstream reporting dashboards if not aligned with analytics stakeholders.
- **API Rate Limits & Polling:** Batch searches and contact `PATCH` requests against HubSpot or connected services can consume API quotas or trigger `429` rate limits if schedules are set too aggressively or batch sizes are misconfigured.
- **Workflow & Alerting Behavior:** Misconfigured triggers, webhooks, or downstream notifications can fail to process events or generate noisy/inaccurate alerts.

Always keep `DRY_RUN=true` initially, test thoroughly against synthetic or non-production records (`zzz_TEST_`), and validate write behavior before enabling live mutations.

## User & Operator Responsibility

You are solely responsible for:

1. **Legal, Privacy & Regulatory Compliance:** Ensuring your data collection, tracking parameters, quarantine logging, and marketing operations comply with applicable laws, regulations, and contractual obligations, including privacy and data-protection frameworks such as GDPR, CCPA/CPRA, and CASL, as well as any applicable workplace or reporting rules.
2. **Platform Terms & Rate Limits:** Adhering to the terms of service, API usage policies, and rate limits of HubSpot, n8n, Slack, and any third-party webhooks or services you integrate.
3. **Environment Isolation & Testing:** Thoroughly testing and validating all changes in a safe staging or sandbox environment with representative test data before connecting any workflow to production CRM data or live operational channels.