# Architecture and product contract

[Plan](README.md) · [Tasks](Tasks.md) · [Contributor guide](Working-on-a-task.md) · [Architecture](Architecture.md) · [Decisions](Decisions.md)

## Product promise

A district-wide interoperable shared-care platform with separately owned native primary care, hospital, pharmacy, diagnostics and patient modules. Support incremental adoption and replacement through versioned clinical interfaces, rather than requiring a district-wide big-bang migration.

## Core system boundaries

Patient identity / organization directory / terminology and FHIR adapters / access and audit / versioned longitudinal record / event backbone / independently owned clinical domains / care coordination / patient portal / operational recovery.

Keep cross-boundary messages versioned, with stable IDs, explicit authority and capability checks. Use the actual host constraints, avoid unsupported platform claims and publish an ADR with fixtures for every foundational choice. Contract examples below are proposals that the owner tasks must validate; they are not working API responses.

## Illustrative contract fixture

```text
clinical event: {"id":"evt1","source":"gp-a","patient":"synthetic-p1","resource":"ServiceRequest","version":1,"status":"submitted","careOwner":"gp-a","ack":"technical-only"}; clinical acceptance is separate and transfers responsibility only by approved policy.
```

## Reference journey

Using synthetic data, a GP refers a verified patient to a hospital, responsibility is explicitly accepted, lab results and discharge medications are reconciled, pharmacy dispenses an authorized item, patient sees released records, and a simulated outage or correction preserves provenance and care ownership.

## Trust boundaries and limits

TypeScript/pnpm/PostgreSQL baseline; CPU-only, no AI/ML or GPU. Local synthetic organization simulators. Clinical specialists, safety officers, data governance and actual applicable external approvals must participate; no live patient data or unauthorized clinical interfaces.

Shared clinical facts retain source authority, versions, uncertainty and explicit responsibility. Clinical safety is continuous. Native modules have separate approved scope and independently deployable boundaries. A year is a planning horizon, not a promise of district-wide replacement or accreditation.

No unreviewed clinical advice, automatic prescribing/triage, inferred absence of data or clinical accreditation claims. Independent safety/governance sign-off required for precise live scope.

## Implementation order

Start with the independent feasibility and security contracts in [E24 · Clinical governance and interoperability architecture](E24-Clinical-governance-and-interoperability-architecture/E24.md). They constrain the existing original feature epics and detailed work packages. Shared contract owners publish deterministic fixture revisions so independent contributors can develop simultaneously. Do not commit to a major model until its feasibility proof has passed. Where a proof fails, document the limitation, revisit scope and reject false claims. Operational design, data recovery and security are local engineering from the beginning; provisioning, hosted staging and production promotion are solely in the last epic.

## Provisional non-functional requirements

Progressively benchmark toward 1M synthetic patients and 5,000 simulated concurrent users; publish achieved scale and latency by domain. Every wrong-patient, duplicate prescription, critical-result, access and downtime hazard has reviewed controls and independent evidence.

Record reference CPU, RAM, disk, kernel/browser/runtime versions, fixture seed, test commands and raw results. A target is not a demonstrated result. Revise thresholds via reviewed ADR with rationale, not by silently reducing benchmark size or dropping failures.

## Failure semantics

Prefer explicit unsupported, conflict, stale, denied, unknown and recoverable-error states over fabricated success. Persist evidence and preserve previously valid state. Use independent oracles and fault injection. No live regulated data or real payment/clinical action until independently authorized for precise scope.
