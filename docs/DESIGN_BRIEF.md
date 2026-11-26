# Design brief: Enterprise Document Workflow Platform

Version: 0.1  
Date: 25 November 2026  
Status: proposal; no implementation exists.  
Repository: `document-workflow-platform`

## 1. Problem and outcome

Document handling spans extraction, matching, approvals and system updates. Extraction alone does not deliver a completed business outcome, and silent errors can be costly.

Desired outcome: Evidence-backed document processing with deterministic business validation and recoverable workflow execution.

## 2. Customer and commercial hypothesis

Accounts-payable and procurement teams; initial buyer: a finance operations manager handling invoice exceptions.

Charge per completed document or case, with a platform minimum and explicit review/integration scope. Validate savings against the complete workflow, including exception handling.

Before a paid pilot, interview prospective buyers, inspect their current workflow, establish a baseline and agree on measurable success criteria. Demand and willingness to pay are hypotheses, not established facts.

## 3. MVP boundary

Invoice intake and purchase-order matching with an exception review queue. Begin with one document language, a defined invoice schema and a mock accounting connector.

### In scope

- PDF/image intake with file-size limits, malware scanning and duplicate detection.
- Typed extraction with field-level page references, missing-value handling and document versioning.
- Deterministic totals, tax, currency and configurable tolerance checks.
- Purchase-order matching and explicit unresolved exceptions.
- Review interface showing source evidence and editable proposed fields.
- Approved export, delivery status, retry management and audit history.

### Out of scope

Autonomous payment execution, legal or tax advice, universal document support, automatic trust in model confidence, or uploading customer documents to unapproved providers.

## 4. Primary user journey

A user uploads an invoice and related purchase order. The service scans and stores the original, extracts structured fields with page evidence, runs duplicate and arithmetic checks, matches line items, then routes a proposed result to review. A reviewer approves the exact validated version before an idempotent accounting export.

The interface must expose current status, evidence, unresolved exceptions and the next available action. Implementation details belong in operator views unless they affect a user decision.

## 5. Architecture proposal

Upload API; quarantine and scan worker; encrypted object store; OCR/extraction adapter; schema validator; matching engine; durable workflow worker; review UI; accounting connector; PostgreSQL. Separate original documents, extraction versions and approved business records.

### Technology direction

Proposed: Python API/workers for document processing, React review UI, PostgreSQL, encrypted object storage and a durable queue. OCR and model providers are replaceable interfaces; pin selected model versions where available.

Start as a modular application with separately isolated workers where required. Keep third-party providers behind typed interfaces. Avoid premature microservices. Record selected dependency versions, deployment assumptions and rejected alternatives when implementation starts.

### Suggested future repository layout

- `apps/web/`: user and administration interfaces.
- `services/api/`: authenticated product API and domain coordination.
- `services/worker/`: durable asynchronous execution and recovery.
- `packages/contracts/`: shared schemas and integration contracts; blockchain projects should keep Solidity separately under `contracts/`.
- `tests/fixtures/`: synthetic or explicitly permitted evaluation data.
- `tests/integration/`: state transitions, adapter failures and recovery scenarios.
- `docs/decisions/`: numbered architecture decisions.
- `infra/`: deployment definitions after the runtime is chosen.

This is a proposed layout, not a scaffold already present.

## 6. Domain model and lifecycle

Core entities: Document, DocumentVersion, ExtractionRun, ExtractedField, EvidenceSpan, Invoice, PurchaseOrder, MatchResult, ExceptionCase, Approval, ExportAttempt.

received → quarantined → extracted → validated → matched → review_required → approved → exporting → exported. Alternative states: rejected, extraction_failed, export_unknown. Reprocessing creates a new immutable extraction version.

All persisted business records carry tenant scope, stable IDs, creation timestamps and a version where concurrent updates are possible. Record external IDs separately from internal IDs. Use database constraints for uniqueness and transaction boundaries for state changes. Persist event/outbox records in the same transaction as the associated business transition.

## 7. API and integration contracts

POST /v1/documents; POST /v1/invoices/{id}/process; GET /v1/cases/{id}; PATCH /v1/cases/{id}/proposed-record; POST /v1/cases/{id}/approve; POST /v1/cases/{id}/export. Use optimistic version checks for review edits and approvals.

Define request/response schemas and error codes before adapter implementation. Store request digests alongside idempotency keys; reject reuse with different payloads. Bound retries and distinguish safe replay from an unknown external side effect. Sign outbound webhooks and support receiver deduplication and replay windows.

## 8. Correctness and security invariants

- Model output is untrusted until schema and deterministic business validation complete.
- Original files and evidence spans remain traceable from every approved field.
- Amounts use decimal arithmetic with explicit currency and rounding rules.
- Editing a record invalidates its prior approval; a reviewer cannot approve a different version accidentally.
- Document text cannot grant tool permissions or initiate external actions.
- An invoice export has a stable idempotency key; uncertain delivery is reconciled before retry.

Authenticate people and services separately. Apply role-based access and tenant isolation at every read/write boundary, including artifacts and background jobs. Keep secrets in an approved secret manager, redact logs and define rotation/revocation procedures. Treat uploaded documents, repository content, RPC responses and model output as untrusted at their respective boundaries.

## 9. Data, AI and evaluation strategy

Create a permissioned or synthetic corpus with labelled fields, evidence spans, totals, duplicate invoices and purchase-order matches. Split by supplier/layout to test generalisation. Measure critical-field exact match, line-item matching accuracy, false auto-clear rate, review minutes per case, cost per completed case and end-to-end completion. Calibrate review thresholds using held-out data rather than model self-confidence.

Use synthetic or explicitly authorized data initially. Version fixtures, evaluator code, prompts and model configuration where applicable. Report denominators, failed cases, latency and cost together; do not publish only a success percentage. Model-based judgments may supplement but cannot replace deterministic domain checks. Blockchain components do not require an AI feature unless a measured use case justifies one.

## 10. Reliability and operations

Assume jobs can be delivered more than once and workers can crash between any two external calls. Persist checkpoints and reconcile uncertain outcomes. Provide bounded retry policies, a dead-letter/exception queue and an operator procedure for manual recovery. Cancellation and timeout behaviour must be specified for each external adapter.

Capture structured logs, correlation IDs, traces, queue age, failure counts, integration latency and per-tenant usage. Never log raw secrets or confidential payloads by default. Add health/readiness endpoints when services exist. Define backup retention, restore procedures and a documented recovery exercise before a pilot.

Performance and availability targets remain open until a representative workload and deployment budget are agreed. Baseline p50/p95 latency, throughput, storage growth and unit cost during the vertical slice; record proposed targets separately from measured results.

## 11. Delivery plan and phase exits

### Phase 1

Foundation: invoice schema, labelled sample corpus, arithmetic rules and extraction baseline.

Exit: demonstrate this phase’s workflow with reproducible evidence and document unresolved failures before proceeding.

### Phase 2

Vertical slice: upload through extraction, validation and review using synthetic documents.

Exit: demonstrate this phase’s workflow with reproducible evidence and document unresolved failures before proceeding.

### Phase 3

Integration: purchase-order matching, approvals and one accounting export adapter.

Exit: demonstrate this phase’s workflow with reproducible evidence and document unresolved failures before proceeding.

### Phase 4

Pilot: layout holdouts, deletion/retention controls, recovery tests and measured case economics.

Exit: demonstrate this phase’s workflow with reproducible evidence and document unresolved failures before proceeding.

## 12. Acceptance scenarios

- A valid invoice and matching purchase order produce a proposed record with source evidence and correct totals.
- A changed bank detail, duplicate invoice or out-of-tolerance amount routes to a named exception.
- Unsupported, corrupted or malicious files fail safely without entering the extraction worker unchecked.
- A stale approval is rejected after an edit, and duplicate export calls create one accounting record.
- A cross-tenant document identifier cannot retrieve another tenant’s files or extracted data.

These are planned checks, not passing test results. Each scenario should become an independent integration or system test where practical. Include restart, duplicate-event and authorization cases before a paid pilot.

## 13. Risks and dependencies

Layout drift, unreliable OCR, confidential document exposure, duplicate ingestion and accounting-system differences. Initially require human approval for every export.

Maintain a risk register with an owner, mitigation and evidence. Production use depends on the final operating model, provider contracts, deployment controls and independent review appropriate to the system; this brief makes no compliance or production-readiness claim.

## 14. Open decisions

- Which invoice types, language and accounting system are supported first?
- Which fields are critical enough to block completion when uncertain?
- What retention period, deployment region and provider data-use terms does the pilot require?
- What independent baseline defines an acceptable false-clear rate?

Assign decision owners and dates when the project begins. Capture consequential decisions in `docs/decisions/`; update this brief when scope changes.

## 15. Immediate next task

Define the invoice schema and arithmetic validator, then create a synthetic corpus and an evidence-viewing review screen before adding model extraction.

Deliver a small reviewable change, fixture-based evidence and a README update describing what actually runs. Do not mark future features as implemented.

## 16. Expansion backlog

- Customer discovery notes and agreed pilot success metrics.
- Detailed component diagrams and trust boundaries.
- Versioned API schemas and example payloads.
- Entity relationships, migrations and retention rules.
- Threat model and integration-specific failure matrix.
- Evaluation report, operating cost model and support assumptions.
- Deployment runbook, incident procedure and recovery evidence.

## 17. Starting references

The following are starting documentation links, not evidence that a particular dependency version has been selected or audited. Verify applicable documentation during implementation.

- https://json-schema.org/
- https://opentelemetry.io/docs/
