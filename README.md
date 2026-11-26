# Enterprise Document Workflow Platform

Evidence-backed document processing with deterministic business validation and recoverable workflow execution.

> Status: design foundation, version 0.1, 25 November 2026. This repository contains planning documents only. No application, contracts, integrations or deployment are implemented yet. Proposed choices and targets require validation.

## Product purpose

Document handling spans extraction, matching, approvals and system updates. Extraction alone does not deliver a completed business outcome, and silent errors can be costly.

## Intended customer

Accounts-payable and procurement teams; initial buyer: a finance operations manager handling invoice exceptions.

## First commercial scope

Invoice intake and purchase-order matching with an exception review queue. Begin with one document language, a defined invoice schema and a mock accounting connector.

## Planned capabilities

- PDF/image intake with file-size limits, malware scanning and duplicate detection.
- Typed extraction with field-level page references, missing-value handling and document versioning.
- Deterministic totals, tax, currency and configurable tolerance checks.
- Purchase-order matching and explicit unresolved exceptions.
- Review interface showing source evidence and editable proposed fields.
- Approved export, delivery status, retry management and audit history.

## Proposed implementation

Proposed: Python API/workers for document processing, React review UI, PostgreSQL, encrypted object storage and a durable queue. OCR and model providers are replaceable interfaces; pin selected model versions where available.

These are initial design proposals, not installed dependencies or compatibility claims. Select and pin versions during implementation and record significant changes as architecture decisions.

## Documentation

- [Design brief](docs/DESIGN_BRIEF.md): product scope, architecture, domain model, invariants, evaluation, delivery phases and open decisions.

## Repository contents

- `README.md`: project overview and entry point.
- `docs/DESIGN_BRIEF.md`: expandable engineering and product brief.
- `.gitignore`: excludes credentials, build output and local runtime files.

Future application directories are proposed in the design brief; they do not exist yet. There is no runnable setup command at this stage.

## First implementation task

Define the invoice schema and arithmetic validator, then create a synthetic corpus and an evidence-viewing review screen before adding model extraction.

## Commercial hypothesis

Charge per completed document or case, with a platform minimum and explicit review/integration scope. Validate savings against the complete workflow, including exception handling.

Pricing, customer demand and production readiness are unvalidated. The initial deliverable is a narrow, measurable vertical slice.

## Development approach

1. Resolve the first-scope decisions in the design brief.
2. Define deterministic contracts and independent acceptance fixtures.
3. Implement the smallest complete workflow with simulated integrations.
4. Add real integrations, recovery behaviour and measured evaluations.
5. Review pilot evidence before expanding scope.

## License

No open-source license has been selected. Adding one is a separate owner decision; repository visibility does not itself grant a license.
