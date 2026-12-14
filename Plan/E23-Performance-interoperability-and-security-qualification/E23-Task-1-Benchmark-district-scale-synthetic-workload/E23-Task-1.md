# E23-T1 · Benchmark district-scale synthetic workload

[Plan](../../README.md) · [Tasks](../../Tasks.md) · [Contributor guide](../../Working-on-a-task.md) · [Architecture](../../Architecture.md) · [Decisions](../../Decisions.md) · [E23 · Performance interoperability and security qualification](../E23.md)

**Phase:** Local implementation and qualification · **Ownership:** `benchmarks,security` · **Kind:** integration

- [ ] Complete and verified

## Deliverable and implementation boundary

Measure records, concurrent users, event backlog and search with documented CPU capacity.

This is an integration envelope for the original plan. Reuse detailed task implementations; do not independently rebuild their interfaces or duplicate modules. Deliver the remaining original scope and the joined behavior. Read the actual checkout first. The [architecture contract](../../Architecture.md) and [decision register](../../Decisions.md) are normative for this plan; a proposed module path is not a mandate to create redundant code.

## Readiness to start

- [E1-T3 · Build reproducible synthetic workspace](../../E1-District-scope-and-clinical-safety-foundations/E1-Task-3-Build-reproducible-synthetic-workspace/E1-Task-3.md) — Clean CPU-only VM runs repeatable synthetic tests without Docker.
- [E24-T4 · Define organizational accountability and care ownership](../../E24-Clinical-governance-and-interoperability-architecture/E24-Task-4-Define-organizational-accountability-and-care-ownership/E24-Task-4.md) — Referral transfer retains sender responsibility until accepted by named recipient.
- [E24-T5 · Define source-of-truth and provenance contracts](../../E24-Clinical-governance-and-interoperability-architecture/E24-Task-5-Define-source-of-truth-and-provenance-contracts/E24-Task-5.md) — External corrected lab result remains traceable to original and source system.

A verified contract or explicitly reviewed fixture is sufficient to start producer/consumer work where the implementation is not yet integrated. Record the fixture version and assumptions in your handoff. The start links above are hard prerequisites; integration links below must be real before completion.

## Integration prerequisites

- [E17-T3 · Implement authorized interface onboarding workflow](../../E17-Cross-organization-messaging-and-integration/E17-Task-3-Implement-authorized-interface-onboarding-workflow/E17-Task-3.md) — Reviewed checklist identifies actual evidence for each supported integration.
- [E19-T3 · Implement configurable administrative workflows](../../E19-Clinical-operations-and-reporting/E19-Task-3-Implement-configurable-administrative-workflows/E19-Task-3.md) — Administrator updates service opening hours with effective date.
- [E20-T3 · Implement security monitoring and redaction](../../E20-Audit-and-security-monitoring/E20-Task-3-Implement-security-monitoring-and-redaction/E20-Task-3.md) — Synthetic bulk access triggers review alert without ML.
- [E21-T3 · Implement post-downtime reconciliation](../../E21-Downtime-continuity-and-recovery/E21-Task-3-Implement-post-downtime-reconciliation/E21-Task-3.md) — Offline synthetic task and result reconcile without duplicate care action.
- [E22-T3 · Conduct clinical usability review](../../E22-Clinical-verification-and-hazard-testing/E22-Task-3-Conduct-clinical-usability-review/E22-Task-3.md) — Document actual feedback, revised workflow and repeat verification.

## Implementation and test procedure

1. Identify the public interface or local module this task owns. Translate the deliverable into a typed contract, explicit state transitions or a bounded algorithm as appropriate. Write an independently specified fixture for the worked example before coding; preserve its inputs and expected result.
2. Implement the stated behavior: Measure records, concurrent users, event backlog and search with documented CPU capacity. Keep the public interface documented, error paths explicit, and code integrated into the actual product entry point or named test harness.
3. Run the positive scenario below; inspect durable output, state or observed behavior rather than merely checking a successful return. Run the failure scenario independently, verify prohibited side effects did not occur, and add regression coverage at the owning boundary.
4. Exercise the real integration prerequisites, run affected suites and compare the result to the reference journey. If this is a contract/proof task, publish the reviewed specification, fixtures, measured results and support limits; do not fabricate a production implementation.

## Worked example / independent oracle

**Input and expected result:** Latency, throughput and consistency meet reviewed target under synthetic load.

**Boundary input and expected result:** Overload produces safe degradation and no clinical data corruption.

Capture exact fixture data, commands, revision and expected versus observed result. Where the contract is not yet settled, record the decision in the decision register and update contract fixtures before downstream implementation. Fixtures must not merely echo output generated by the system under test.

## Acceptance criteria

- [ ] Latency, throughput and consistency meet reviewed target under synthetic load.
- [ ] Overload produces safe degradation and no clinical data corruption.
- [ ] Public contract, regression tests and error behavior are documented; actual integration prerequisites pass. Any unsupported capabilities remain visibly unsupported.
- [ ] The relevant [release criteria](../../Release-criteria.md) and threat/safety constraints are met or explicitly identified as unverified. Do not check completion based only on a mocked or unexecuted test.

## Related work and ownership

- None.

Coordinate with the owners above if scope overlaps. Detailed engineering slices own their features; integration envelopes own compatibility and end-to-end evidence. A related-work link is not a hard dependency.

## Evidence and handoff

- Revision / review: _pending_
- Commands and fixture IDs: _pending_
- Positive and negative observed results: _pending_
- Integration evidence, unresolved limits, and changed contract versions: _pending_

### Direct dependants (start or completion)

- [E23-T2 · Run independent security and privacy testing](../E23-Task-2-Run-independent-security-and-privacy-testing/E23-Task-2.md)
- [E23-T4 · Implement per-domain capacity and failure budgets](../E23-Task-4-Implement-per-domain-capacity-and-failure-budgets/E23-Task-4.md)
- [E39-T1 · Qualify full local district journey](../../E39-Production-readiness-and-approvals/E39-Task-1-Qualify-full-local-district-journey/E39-Task-1.md)
