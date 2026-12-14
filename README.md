# District Health Platform

A district-wide interoperable shared-care platform with separately owned native primary care, hospital, pharmacy, diagnostics and patient modules. Support incremental adoption and replacement through versioned clinical interfaces, rather than requiring a district-wide big-bang migration.

**Status:** Planning only · **Priority:** 3 (tied) · **Licence:** Apache-2.0

## Product target

Using synthetic data, a GP refers a verified patient to a hospital, responsibility is explicitly accepted, lab results and discharge medications are reconciled, pharmacy dispenses an authorized item, patient sees released records, and a simulated outage or correction preserves provenance and care ownership.

## Technical constraints

TypeScript/pnpm/PostgreSQL baseline; CPU-only, no AI/ML or GPU. Local synthetic organization simulators. Clinical specialists, safety officers, data governance and actual applicable external approvals must participate; no live patient data or unauthorized clinical interfaces.

Shared clinical facts retain source authority, versions, uncertainty and explicit responsibility. Clinical safety is continuous. Native modules have separate approved scope and independently deployable boundaries. A year is a planning horizon, not a promise of district-wide replacement or accreditation.

## Start here

- [Plan and parallel starting tasks](Plan/README.md)
- [Architecture and product contract](Plan/Architecture.md)
- [All 227 tasks](Plan/Tasks.md)
- [Contributor/agent workflow](Plan/Working-on-a-task.md)
- [Decision register](Plan/Decisions.md)
- [Release gates](Plan/Release-criteria.md)
- [Audit changes](Plan/Audit-changes.md)
- [Dependency graph](Plan/Dependencies.json)

The 40-epic plan is locally verifiable first, with hosting and deployment last. No features are implemented or verified yet. All code and future contributions are subject to the [licence](LICENSE) and [security policy](SECURITY.md).
