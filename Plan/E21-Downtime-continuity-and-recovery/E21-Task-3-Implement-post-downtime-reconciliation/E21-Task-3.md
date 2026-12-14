# E21-T3 · Implement post-downtime reconciliation

[Plan](../../README.md) · [Tasks](../../Tasks.md) · [Contributor guide](../../Working-on-a-task.md) · [Architecture](../../Architecture.md) · [Decisions](../../Decisions.md) · [E21 · Downtime continuity and recovery](../E21.md)

**Phase:** Local implementation and qualification · **Ownership:** `packages/recovery,docs/downtime` · **Kind:** integration

- [ ] Complete and verified

## Deliverable and implementation boundary

Replay queued events idempotently, resolve conflicting orders and notify responsible clinician.

This is an integration envelope for the original plan. Reuse detailed task implementations; do not independently rebuild their interfaces or duplicate modules. Deliver the remaining original scope and the joined behavior. Read the actual checkout first. The [architecture contract](../../Architecture.md) and [decision register](../../Decisions.md) are normative for this plan; a proposed module path is not a mandate to create redundant code.

## Readiness to start

- [E1-T3 · Build reproducible synthetic workspace](../../E1-District-scope-and-clinical-safety-foundations/E1-Task-3-Build-reproducible-synthetic-workspace/E1-Task-3.md) — Clean CPU-only VM runs repeatable synthetic tests without Docker.
- [E24-T4 · Define organizational accountability and care ownership](../../E24-Clinical-governance-and-interoperability-architecture/E24-Task-4-Define-organizational-accountability-and-care-ownership/E24-Task-4.md) — Referral transfer retains sender responsibility until accepted by named recipient.
- [E24-T5 · Define source-of-truth and provenance contracts](../../E24-Clinical-governance-and-interoperability-architecture/E24-Task-5-Define-source-of-truth-and-provenance-contracts/E24-Task-5.md) — External corrected lab result remains traceable to original and source system.

A verified contract or explicitly reviewed fixture is sufficient to start producer/consumer work where the implementation is not yet integrated. Record the fixture version and assumptions in your handoff. The start links above are hard prerequisites; integration links below must be real before completion.

## Integration prerequisites

- [E21-T2 · Implement backup restore and disaster recovery](../E21-Task-2-Implement-backup-restore-and-disaster-recovery/E21-Task-2.md) — Restored district record matches independently verified checkpoints.
- [E37-T6 · Define degraded-mode and downtime policy per domain](../../E37-District-operations-migration-and-resilience/E37-Task-6-Define-degraded-mode-and-downtime-policy-per-domain/E37-Task-6.md) — Network partition preserves safe local read and records freshness.
- [E37-T7 · Implement offline clinical action journal](../../E37-District-operations-migration-and-resilience/E37-Task-7-Implement-offline-clinical-action-journal/E37-Task-7.md) — Authorized offline note reconciles once when connectivity resumes.
- [E37-T8 · Implement backup and point-in-time restore verification](../../E37-District-operations-migration-and-resilience/E37-Task-8-Implement-backup-and-point-in-time-restore-verification/E37-Task-8.md) — Restored district preserves clinical versions, audit and event queues.
- [E21-T4 · Implement downtime drill checklist per organization](../E21-Task-4-Implement-downtime-drill-checklist-per-organization/E21-Task-4.md) — Simulated outage uses approved fallback and tracks outstanding work.

## Implementation and test procedure

1. Identify the public interface or local module this task owns. Translate the deliverable into a typed contract, explicit state transitions or a bounded algorithm as appropriate. Write an independently specified fixture for the worked example before coding; preserve its inputs and expected result.
2. Implement the stated behavior: Replay queued events idempotently, resolve conflicting orders and notify responsible clinician. Keep the public interface documented, error paths explicit, and code integrated into the actual product entry point or named test harness.
3. Run the positive scenario below; inspect durable output, state or observed behavior rather than merely checking a successful return. Run the failure scenario independently, verify prohibited side effects did not occur, and add regression coverage at the owning boundary.
4. Exercise the real integration prerequisites, run affected suites and compare the result to the reference journey. If this is a contract/proof task, publish the reviewed specification, fixtures, measured results and support limits; do not fabricate a production implementation.

## Worked example / independent oracle

**Input and expected result:** Offline synthetic task and result reconcile without duplicate care action.

**Boundary input and expected result:** Ambiguous conflicting record remains unresolved pending clinical review.

Capture exact fixture data, commands, revision and expected versus observed result. Where the contract is not yet settled, record the decision in the decision register and update contract fixtures before downstream implementation. Fixtures must not merely echo output generated by the system under test.

## Acceptance criteria

- [ ] Offline synthetic task and result reconcile without duplicate care action.
- [ ] Ambiguous conflicting record remains unresolved pending clinical review.
- [ ] Public contract, regression tests and error behavior are documented; actual integration prerequisites pass. Any unsupported capabilities remain visibly unsupported.
- [ ] The relevant [release criteria](../../Release-criteria.md) and threat/safety constraints are met or explicitly identified as unverified. Do not check completion based only on a mocked or unexecuted test.

## Related work and ownership

- [E37-T6 · Define degraded-mode and downtime policy per domain](../../E37-District-operations-migration-and-resilience/E37-Task-6-Define-degraded-mode-and-downtime-policy-per-domain/E37-Task-6.md)
- [E37-T7 · Implement offline clinical action journal](../../E37-District-operations-migration-and-resilience/E37-Task-7-Implement-offline-clinical-action-journal/E37-Task-7.md)
- [E37-T8 · Implement backup and point-in-time restore verification](../../E37-District-operations-migration-and-resilience/E37-Task-8-Implement-backup-and-point-in-time-restore-verification/E37-Task-8.md)

Coordinate with the owners above if scope overlaps. Detailed engineering slices own their features; integration envelopes own compatibility and end-to-end evidence. A related-work link is not a hard dependency.

## Evidence and handoff

- Revision / review: _pending_
- Commands and fixture IDs: _pending_
- Positive and negative observed results: _pending_
- Integration evidence, unresolved limits, and changed contract versions: _pending_

### Direct dependants (start or completion)

- [E22-T1 · Build independent clinical journey truth set](../../E22-Clinical-verification-and-hazard-testing/E22-Task-1-Build-independent-clinical-journey-truth-set/E22-Task-1.md)
- [E23-T1 · Benchmark district-scale synthetic workload](../../E23-Performance-interoperability-and-security-qualification/E23-Task-1-Benchmark-district-scale-synthetic-workload/E23-Task-1.md)
- [E39-T1 · Qualify full local district journey](../../E39-Production-readiness-and-approvals/E39-Task-1-Qualify-full-local-district-journey/E39-Task-1.md)
