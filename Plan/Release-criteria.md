# Release criteria and evidence gates

[Plan](README.md) · [Tasks](Tasks.md) · [Contributor guide](Working-on-a-task.md) · [Architecture](Architecture.md) · [Decisions](Decisions.md)

## Local qualification (before hosting)

- [ ] Reference journey works from fresh CPU-only checkout without Docker, AI/ML or paid external infrastructure.
- [ ] All feature tasks completed with actual positive, failure and integration evidence; unresolved unsupported combinations excluded from support claims.
- [ ] Early threat model and architecture decisions reviewed, high/critical security findings fixed and independently rechecked; permissions and recovery exercised.
- [ ] Reproducible artifacts, pinned dependencies, license/SBOM inventory, versioned migration and rollback; backup restored and verified locally. No credentials or private records committed.
- [ ] Operational topology, monitoring, capacity, failure drills, upgrade, incident response, operator/user docs and support matrix rehearsed with local fixtures.
- [ ] Performance: Progressively benchmark toward 1M synthetic patients and 5,000 simulated concurrent users; publish achieved scale and latency by domain. Every wrong-patient, duplicate prescription, critical-result, access and downtime hazard has reviewed controls and independent evidence. Actual observed numbers and limitations must be recorded.

## Product-specific gate

Shared clinical facts retain source authority, versions, uncertainty and explicit responsibility. Clinical safety is continuous. Native modules have separate approved scope and independently deployable boundaries. A year is a planning horizon, not a promise of district-wide replacement or accreditation.

No unreviewed clinical advice, automatic prescribing/triage, inferred absence of data or clinical accreditation claims. Independent safety/governance sign-off required for precise live scope.

The local candidate and regulated/live approval are separate evidence: synthetic development is possible without access to live systems. Actual external authorizations, approved specialist reviews and security/operational evidence must exist before any affected production scope can launch. No unchecked approval can be inferred from a software test.

## Final hosting and deployment only

Follow [E40 · Hosting and final clinical deployment](E40-Hosting-and-final-clinical-deployment/E40.md) only after [E39 · Production readiness and approvals](E39-Production-readiness-and-approvals/E39.md) is complete. Select approved infrastructure, configure production secrets and network policies, provision hosted staging, rehearse rollback and restore, perform smoke checks, then launch approved scope. No production resources are created by this planning repository.
