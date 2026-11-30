# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-11-30

### Added
- Initial n8n workflow (`workflow.json`) supporting inbound webhook payloads and scheduled batch HubSpot contact UTM audits.
- Canonical taxonomy normalization for `utm_source`, `utm_medium`, and `utm_campaign` (`lowercase_snake_case` normalization and alias mapping such as `LI` and `linkedin.com` to `linkedin`).
- Source-medium pair validation, campaign naming pattern enforcement, and quarantine isolation for rogue query parameters while retaining known click IDs.
- Safe `DRY_RUN` gate, live HubSpot contact `PATCH` execution, and retry/backoff handling for `429` and `5xx` responses.
- Aggregated audit summary output (`Code: Build Taxonomy Audit Report`) and sanitized sample output in `examples/sample-output.md`.
- Complete repository documentation including `README.md`, `DISCLAIMER.md`, `LICENSE`, `.env.example`, and `.gitignore`.