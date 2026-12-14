# E14-T3 · Implement acknowledgement and result follow-up

[Plan](../../README.md) · [Tasks](../../Tasks.md) · [Contributor guide](../../Working-on-a-task.md) · [Architecture](../../Architecture.md) · [Decisions](../../Decisions.md) · [E14 · Laboratory and diagnostic results](../E14.md)

**Phase:** Local implementation and qualification · **Ownership:** `packages/results` · **Kind:** integration

- [ ] Complete and verified

## Deliverable and implementation boundary

Route critical/abnormal flags as provided by authorized source, assign responsible clinician and record review.

This is an integration envelope for the original plan. Reuse detailed task implementations; do not independently rebuild their interfaces or duplicate modules. Deliver the remaining original scope and the joined behavior. Read the actual checkout first. The [architecture contract](../../Architecture.md) and [decision register](../../Decisions.md) are normative for this plan; a proposed module path is not a mandate to create redundant code.

## Readiness to start

- [E1-T3 · Build reproducible synthetic workspace](../../E1-District-scope-and-clinical-safety-foundations/E1-Task-3-Build-reproducible-synthetic-workspace/E1-Task-3.md) — Clean CPU-only VM runs repeatable synthetic tests without Docker.
- [E24-T4 · Define organizational accountability and care ownership](../../E24-Clinical-governance-and-interoperability-architecture/E24-Task-4-Define-organizational-accountability-and-care-ownership/E24-Task-4.md) — Referral transfer retains sender responsibility until accepted by named recipient.
- [E24-T5 · Define source-of-truth and provenance contracts](../../E24-Clinical-governance-and-interoperability-architecture/E24-Task-5-Define-source-of-truth-and-provenance-contracts/E24-Task-5.md) — External corrected lab result remains traceable to original and source system.

A verified contract or explicitly reviewed fixture is sufficient to start producer/consumer work where the implementation is not yet integrated. Record the fixture version and assumptions in your handoff. The start links above are hard prerequisites; integration links below must be real before completion.

## Integration prerequisites

- [E14-T2 · Implement observation and result ingestion](../E14-Task-2-Implement-observation-and-result-ingestion/E14-Task-2.md) — GP sees verified synthetic result and correction history.
- [E35-T1 · Implement diagnostic order and requested test catalogue](../../E35-Laboratory-and-diagnostics-workflows/E35-Task-1-Implement-diagnostic-order-and-requested-test-catalogue/E35-Task-1.md) — Clinician requests supported test with correct source and patient.
- [E35-T2 · Implement specimen identity and accessioning](../../E35-Laboratory-and-diagnostics-workflows/E35-Task-2-Implement-specimen-identity-and-accessioning/E35-Task-2.md) — Specimen maps to order with two verified identifiers.
- [E35-T3 · Implement specimen acceptance and rejection](../../E35-Laboratory-and-diagnostics-workflows/E35-Task-3-Implement-specimen-acceptance-and-rejection/E35-Task-3.md) — Rejected sample triggers recollection follow-up, not result absence.
- [E35-T4 · Implement analytical observation contract](../../E35-Laboratory-and-diagnostics-workflows/E35-Task-4-Implement-analytical-observation-contract/E35-Task-4.md) — Numeric and qualitative results retain original method and range.
- [E35-T5 · Implement reference range and unit provenance](../../E35-Laboratory-and-diagnostics-workflows/E35-Task-5-Implement-reference-range-and-unit-provenance/E35-Task-5.md) — Same analyte from two labs displays distinct reference intervals.
- [E35-T6 · Implement preliminary final and corrected result lifecycle](../../E35-Laboratory-and-diagnostics-workflows/E35-Task-6-Implement-preliminary-final-and-corrected-result-lifecycle/E35-Task-6.md) — Corrected result supersedes displayed value while original remains accessible.
- [E35-T7 · Implement critical result escalation and closed loop](../../E35-Laboratory-and-diagnostics-workflows/E35-Task-7-Implement-critical-result-escalation-and-closed-loop/E35-Task-7.md) — Critical result reaches ordering clinician/cover and remains open until acknowledged and action assigned.
- [E35-T8 · Implement diagnostic report grouping](../../E35-Laboratory-and-diagnostics-workflows/E35-Task-8-Implement-diagnostic-report-grouping/E35-Task-8.md) — Panel report contains exact associated observations and statuses.
- [E14-T4 · Implement lab result acknowledgement and action distinction](../E14-Task-4-Implement-lab-result-acknowledgement-and-action-distinction/E14-Task-4.md) — Clinician acknowledges and creates follow-up task.

## Implementation and test procedure

1. Identify the public interface or local module this task owns. Translate the deliverable into a typed contract, explicit state transitions or a bounded algorithm as appropriate. Write an independently specified fixture for the worked example before coding; preserve its inputs and expected result.
2. Implement the stated behavior: Route critical/abnormal flags as provided by authorized source, assign responsible clinician and record review. Keep the public interface documented, error paths explicit, and code integrated into the actual product entry point or named test harness.
3. Run the positive scenario below; inspect durable output, state or observed behavior rather than merely checking a successful return. Run the failure scenario independently, verify prohibited side effects did not occur, and add regression coverage at the owning boundary.
4. Exercise the real integration prerequisites, run affected suites and compare the result to the reference journey. If this is a contract/proof task, publish the reviewed specification, fixtures, measured results and support limits; do not fabricate a production implementation.

## Worked example / independent oracle

**Input and expected result:** Result is acknowledged and linked follow-up completed.

**Boundary input and expected result:** Unacknowledged result escalates without pretending a notification is clinical review.

Capture exact fixture data, commands, revision and expected versus observed result. Where the contract is not yet settled, record the decision in the decision register and update contract fixtures before downstream implementation. Fixtures must not merely echo output generated by the system under test.

## Acceptance criteria

- [ ] Result is acknowledged and linked follow-up completed.
- [ ] Unacknowledged result escalates without pretending a notification is clinical review.
- [ ] Public contract, regression tests and error behavior are documented; actual integration prerequisites pass. Any unsupported capabilities remain visibly unsupported.
- [ ] The relevant [release criteria](../../Release-criteria.md) and threat/safety constraints are met or explicitly identified as unverified. Do not check completion based only on a mocked or unexecuted test.

## Related work and ownership

- [E35-T1 · Implement diagnostic order and requested test catalogue](../../E35-Laboratory-and-diagnostics-workflows/E35-Task-1-Implement-diagnostic-order-and-requested-test-catalogue/E35-Task-1.md)
- [E35-T2 · Implement specimen identity and accessioning](../../E35-Laboratory-and-diagnostics-workflows/E35-Task-2-Implement-specimen-identity-and-accessioning/E35-Task-2.md)
- [E35-T3 · Implement specimen acceptance and rejection](../../E35-Laboratory-and-diagnostics-workflows/E35-Task-3-Implement-specimen-acceptance-and-rejection/E35-Task-3.md)
- [E35-T4 · Implement analytical observation contract](../../E35-Laboratory-and-diagnostics-workflows/E35-Task-4-Implement-analytical-observation-contract/E35-Task-4.md)
- [E35-T5 · Implement reference range and unit provenance](../../E35-Laboratory-and-diagnostics-workflows/E35-Task-5-Implement-reference-range-and-unit-provenance/E35-Task-5.md)
- [E35-T6 · Implement preliminary final and corrected result lifecycle](../../E35-Laboratory-and-diagnostics-workflows/E35-Task-6-Implement-preliminary-final-and-corrected-result-lifecycle/E35-Task-6.md)
- [E35-T7 · Implement critical result escalation and closed loop](../../E35-Laboratory-and-diagnostics-workflows/E35-Task-7-Implement-critical-result-escalation-and-closed-loop/E35-Task-7.md)
- [E35-T8 · Implement diagnostic report grouping](../../E35-Laboratory-and-diagnostics-workflows/E35-Task-8-Implement-diagnostic-report-grouping/E35-Task-8.md)

Coordinate with the owners above if scope overlaps. Detailed engineering slices own their features; integration envelopes own compatibility and end-to-end evidence. A related-work link is not a hard dependency.

## Evidence and handoff

- Revision / review: _pending_
- Commands and fixture IDs: _pending_
- Positive and negative observed results: _pending_
- Integration evidence, unresolved limits, and changed contract versions: _pending_

### Direct dependants (start or completion)

- [E16-T1 · Implement accessible patient timeline](../../E16-Patient-portal-and-proxy-access/E16-Task-1-Implement-accessible-patient-timeline/E16-Task-1.md)
- [E18-T1 · Implement secure role-scoped notification routing](../../E18-Operational-communications-and-notifications/E18-Task-1-Implement-secure-role-scoped-notification-routing/E18-Task-1.md)
- [E22-T1 · Build independent clinical journey truth set](../../E22-Clinical-verification-and-hazard-testing/E22-Task-1-Build-independent-clinical-journey-truth-set/E22-Task-1.md)
- [E39-T1 · Qualify full local district journey](../../E39-Production-readiness-and-approvals/E39-Task-1-Qualify-full-local-district-journey/E39-Task-1.md)
