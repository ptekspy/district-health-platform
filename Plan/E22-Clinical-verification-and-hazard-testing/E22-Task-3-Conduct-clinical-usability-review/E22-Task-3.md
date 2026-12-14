# E22-T3 · Conduct clinical usability review

[Plan](../../README.md) · [Tasks](../../Tasks.md) · [Contributor guide](../../Working-on-a-task.md) · [Architecture](../../Architecture.md) · [Decisions](../../Decisions.md) · [E22 · Clinical verification and hazard testing](../E22.md)

**Phase:** Local implementation and qualification · **Ownership:** `tests/clinical,safety` · **Kind:** integration

- [ ] Complete and verified

## Deliverable and implementation boundary

Use authorized clinicians/pharmacists to evaluate task flows and error recovery against synthetic cases.

This is an integration envelope for the original plan. Reuse detailed task implementations; do not independently rebuild their interfaces or duplicate modules. Deliver the remaining original scope and the joined behavior. Read the actual checkout first. The [architecture contract](../../Architecture.md) and [decision register](../../Decisions.md) are normative for this plan; a proposed module path is not a mandate to create redundant code.

## Readiness to start

- [E1-T3 · Build reproducible synthetic workspace](../../E1-District-scope-and-clinical-safety-foundations/E1-Task-3-Build-reproducible-synthetic-workspace/E1-Task-3.md) — Clean CPU-only VM runs repeatable synthetic tests without Docker.
- [E24-T4 · Define organizational accountability and care ownership](../../E24-Clinical-governance-and-interoperability-architecture/E24-Task-4-Define-organizational-accountability-and-care-ownership/E24-Task-4.md) — Referral transfer retains sender responsibility until accepted by named recipient.
- [E24-T5 · Define source-of-truth and provenance contracts](../../E24-Clinical-governance-and-interoperability-architecture/E24-Task-5-Define-source-of-truth-and-provenance-contracts/E24-Task-5.md) — External corrected lab result remains traceable to original and source system.

A verified contract or explicitly reviewed fixture is sufficient to start producer/consumer work where the implementation is not yet integrated. Record the fixture version and assumptions in your handoff. The start links above are hard prerequisites; integration links below must be real before completion.

## Integration prerequisites

- [E22-T2 · Exercise safety hazards and negative scenarios](../E22-Task-2-Exercise-safety-hazards-and-negative-scenarios/E22-Task-2.md) — Each hazard has verified control and evidence or blocked release status.
- [E38-T1 · Create independent GP-to-hospital-to-pharmacy reference journey](../../E38-Clinical-qualification-and-domain-acceptance/E38-Task-1-Create-independent-GP-to-hospital-to-pharmacy-reference-journey/E38-Task-1.md) — Each event and handoff matches independent expected trace.
- [E38-T2 · Create wrong-patient and identity hazard scenarios](../../E38-Clinical-qualification-and-domain-acceptance/E38-Task-2-Create-wrong-patient-and-identity-hazard-scenarios/E38-Task-2.md) — Every hazardous mutation fails or follows approved manual workflow.
- [E38-T3 · Create medication safety scenario matrix](../../E38-Clinical-qualification-and-domain-acceptance/E38-Task-3-Create-medication-safety-scenario-matrix/E38-Task-3.md) — Expected reviewed warnings, hard stops and escalations occur with trace.
- [E38-T4 · Create results and referral closed-loop hazard matrix](../../E38-Clinical-qualification-and-domain-acceptance/E38-Task-4-Create-results-and-referral-closed-loop-hazard-matrix/E38-Task-4.md) — Tasks remain owned and unresolved until actual action recorded.
- [E38-T5 · Create authorization and confidentiality negative matrix](../../E38-Clinical-qualification-and-domain-acceptance/E38-Task-5-Create-authorization-and-confidentiality-negative-matrix/E38-Task-5.md) — Denied access leaves no sensitive data or side channel and audit records safe fields.
- [E38-T6 · Create network partition and downtime clinical scenarios](../../E38-Clinical-qualification-and-domain-acceptance/E38-Task-6-Create-network-partition-and-downtime-clinical-scenarios/E38-Task-6.md) — Every module exposes freshness and safe operating mode.
- [E38-T7 · Qualify accessibility and clinician human factors](../../E38-Clinical-qualification-and-domain-acceptance/E38-Task-7-Qualify-accessibility-and-clinician-human-factors/E38-Task-7.md) — Document observed errors, revised interaction and rerun acceptance.
- [E22-T4 · Implement clinical safety traceability matrix](../E22-Task-4-Implement-clinical-safety-traceability-matrix/E22-Task-4.md) — Reviewer traces wrong-patient hazard through evidence.

## Implementation and test procedure

1. Identify the public interface or local module this task owns. Translate the deliverable into a typed contract, explicit state transitions or a bounded algorithm as appropriate. Write an independently specified fixture for the worked example before coding; preserve its inputs and expected result.
2. Implement the stated behavior: Use authorized clinicians/pharmacists to evaluate task flows and error recovery against synthetic cases. Keep the public interface documented, error paths explicit, and code integrated into the actual product entry point or named test harness.
3. Run the positive scenario below; inspect durable output, state or observed behavior rather than merely checking a successful return. Run the failure scenario independently, verify prohibited side effects did not occur, and add regression coverage at the owning boundary.
4. Exercise the real integration prerequisites, run affected suites and compare the result to the reference journey. If this is a contract/proof task, publish the reviewed specification, fixtures, measured results and support limits; do not fabricate a production implementation.

## Worked example / independent oracle

**Input and expected result:** Document actual feedback, revised workflow and repeat verification.

**Boundary input and expected result:** Absent specialists or unresolved safety findings block clinical deployment.

Capture exact fixture data, commands, revision and expected versus observed result. Where the contract is not yet settled, record the decision in the decision register and update contract fixtures before downstream implementation. Fixtures must not merely echo output generated by the system under test.

## Acceptance criteria

- [ ] Document actual feedback, revised workflow and repeat verification.
- [ ] Absent specialists or unresolved safety findings block clinical deployment.
- [ ] Public contract, regression tests and error behavior are documented; actual integration prerequisites pass. Any unsupported capabilities remain visibly unsupported.
- [ ] The relevant [release criteria](../../Release-criteria.md) and threat/safety constraints are met or explicitly identified as unverified. Do not check completion based only on a mocked or unexecuted test.

## Related work and ownership

- [E38-T1 · Create independent GP-to-hospital-to-pharmacy reference journey](../../E38-Clinical-qualification-and-domain-acceptance/E38-Task-1-Create-independent-GP-to-hospital-to-pharmacy-reference-journey/E38-Task-1.md)
- [E38-T2 · Create wrong-patient and identity hazard scenarios](../../E38-Clinical-qualification-and-domain-acceptance/E38-Task-2-Create-wrong-patient-and-identity-hazard-scenarios/E38-Task-2.md)
- [E38-T3 · Create medication safety scenario matrix](../../E38-Clinical-qualification-and-domain-acceptance/E38-Task-3-Create-medication-safety-scenario-matrix/E38-Task-3.md)
- [E38-T4 · Create results and referral closed-loop hazard matrix](../../E38-Clinical-qualification-and-domain-acceptance/E38-Task-4-Create-results-and-referral-closed-loop-hazard-matrix/E38-Task-4.md)
- [E38-T5 · Create authorization and confidentiality negative matrix](../../E38-Clinical-qualification-and-domain-acceptance/E38-Task-5-Create-authorization-and-confidentiality-negative-matrix/E38-Task-5.md)
- [E38-T6 · Create network partition and downtime clinical scenarios](../../E38-Clinical-qualification-and-domain-acceptance/E38-Task-6-Create-network-partition-and-downtime-clinical-scenarios/E38-Task-6.md)
- [E38-T7 · Qualify accessibility and clinician human factors](../../E38-Clinical-qualification-and-domain-acceptance/E38-Task-7-Qualify-accessibility-and-clinician-human-factors/E38-Task-7.md)

Coordinate with the owners above if scope overlaps. Detailed engineering slices own their features; integration envelopes own compatibility and end-to-end evidence. A related-work link is not a hard dependency.

## Evidence and handoff

- Revision / review: _pending_
- Commands and fixture IDs: _pending_
- Positive and negative observed results: _pending_
- Integration evidence, unresolved limits, and changed contract versions: _pending_

### Direct dependants (start or completion)

- [E23-T1 · Benchmark district-scale synthetic workload](../../E23-Performance-interoperability-and-security-qualification/E23-Task-1-Benchmark-district-scale-synthetic-workload/E23-Task-1.md)
- [E39-T1 · Qualify full local district journey](../../E39-Production-readiness-and-approvals/E39-Task-1-Qualify-full-local-district-journey/E39-Task-1.md)
