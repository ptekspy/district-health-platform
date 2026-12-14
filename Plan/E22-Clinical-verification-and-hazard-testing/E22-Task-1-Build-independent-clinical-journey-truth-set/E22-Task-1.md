# E22-T1 · Build independent clinical journey truth set

[Plan](../../README.md) · [Tasks](../../Tasks.md) · [Contributor guide](../../Working-on-a-task.md) · [Architecture](../../Architecture.md) · [Decisions](../../Decisions.md) · [E22 · Clinical verification and hazard testing](../E22.md)

**Phase:** Local implementation and qualification · **Ownership:** `tests/clinical,safety` · **Kind:** integration

- [ ] Complete and verified

## Deliverable and implementation boundary

Create synthetic reference events and expected patient, medication and responsibility outcomes reviewed by domain experts.

This is an integration envelope for the original plan. Reuse detailed task implementations; do not independently rebuild their interfaces or duplicate modules. Deliver the remaining original scope and the joined behavior. Read the actual checkout first. The [architecture contract](../../Architecture.md) and [decision register](../../Decisions.md) are normative for this plan; a proposed module path is not a mandate to create redundant code.

## Readiness to start

- [E1-T3 · Build reproducible synthetic workspace](../../E1-District-scope-and-clinical-safety-foundations/E1-Task-3-Build-reproducible-synthetic-workspace/E1-Task-3.md) — Clean CPU-only VM runs repeatable synthetic tests without Docker.
- [E24-T4 · Define organizational accountability and care ownership](../../E24-Clinical-governance-and-interoperability-architecture/E24-Task-4-Define-organizational-accountability-and-care-ownership/E24-Task-4.md) — Referral transfer retains sender responsibility until accepted by named recipient.
- [E24-T5 · Define source-of-truth and provenance contracts](../../E24-Clinical-governance-and-interoperability-architecture/E24-Task-5-Define-source-of-truth-and-provenance-contracts/E24-Task-5.md) — External corrected lab result remains traceable to original and source system.

A verified contract or explicitly reviewed fixture is sufficient to start producer/consumer work where the implementation is not yet integrated. Record the fixture version and assumptions in your handoff. The start links above are hard prerequisites; integration links below must be real before completion.

## Integration prerequisites

- [E8-T3 · Implement problems allergies and clinical history](../../E8-Clinical-encounter-and-GP-workflow/E8-Task-3-Implement-problems-allergies-and-clinical-history/E8-Task-3.md) — Patient summary distinguishes verified allergy from unconfirmed report.
- [E9-T3 · Implement cross-organization care tasks](../../E9-Referrals-and-care-coordination/E9-Task-3-Implement-cross-organization-care-tasks/E9-Task-3.md) — Discharge follow-up reaches correct GP team and is acknowledged.
- [E10-T3 · Implement waitlist and operational visibility](../../E10-Appointments-and-scheduling/E10-Task-3-Implement-waitlist-and-operational-visibility/E10-Task-3.md) — Authorized coordinator finds eligible available slots and confirms choice.
- [E11-T3 · Implement discharge planning](../../E11-Hospital-admissions-and-ward-operations/E11-Task-3-Implement-discharge-planning/E11-Task-3.md) — Discharge summary reaches GP and patient with follow-up tasks.
- [E12-T3 · Implement medication reconciliation](../../E12-Medication-and-prescribing-workflow/E12-Task-3-Implement-medication-reconciliation/E12-Task-3.md) — Discharge changes are reconciled and GP receives updated list.
- [E13-T3 · Implement medication stock and reconciliation](../../E13-Pharmacy-and-dispensing/E13-Task-3-Implement-medication-stock-and-reconciliation/E13-Task-3.md) — Dispense reduces correct stock and audit links to prescription.
- [E14-T3 · Implement acknowledgement and result follow-up](../../E14-Laboratory-and-diagnostic-results/E14-Task-3-Implement-acknowledgement-and-result-follow-up/E14-Task-3.md) — Result is acknowledged and linked follow-up completed.
- [E15-T3 · Implement document reconciliation and correction](../../E15-Imaging-and-external-documents/E15-Task-3-Implement-document-reconciliation-and-correction/E15-Task-3.md) — Updated report is clearly current and prior version retrievable.
- [E16-T3 · Implement proxy and family permissions](../../E16-Patient-portal-and-proxy-access/E16-Task-3-Implement-proxy-and-family-permissions/E16-Task-3.md) — Authorized synthetic proxy sees only approved records.
- [E18-T3 · Implement communication history and accessibility](../../E18-Operational-communications-and-notifications/E18-Task-3-Implement-communication-history-and-accessibility/E18-Task-3.md) — Clinician and patient see permitted communication history.
- [E21-T3 · Implement post-downtime reconciliation](../../E21-Downtime-continuity-and-recovery/E21-Task-3-Implement-post-downtime-reconciliation/E21-Task-3.md) — Offline synthetic task and result reconcile without duplicate care action.

## Implementation and test procedure

1. Identify the public interface or local module this task owns. Translate the deliverable into a typed contract, explicit state transitions or a bounded algorithm as appropriate. Write an independently specified fixture for the worked example before coding; preserve its inputs and expected result.
2. Implement the stated behavior: Create synthetic reference events and expected patient, medication and responsibility outcomes reviewed by domain experts. Keep the public interface documented, error paths explicit, and code integrated into the actual product entry point or named test harness.
3. Run the positive scenario below; inspect durable output, state or observed behavior rather than merely checking a successful return. Run the failure scenario independently, verify prohibited side effects did not occur, and add regression coverage at the owning boundary.
4. Exercise the real integration prerequisites, run affected suites and compare the result to the reference journey. If this is a contract/proof task, publish the reviewed specification, fixtures, measured results and support limits; do not fabricate a production implementation.

## Worked example / independent oracle

**Input and expected result:** Test oracle compares every handoff and source identity.

**Boundary input and expected result:** Missing clinical review is explicitly identified as unverified.

Capture exact fixture data, commands, revision and expected versus observed result. Where the contract is not yet settled, record the decision in the decision register and update contract fixtures before downstream implementation. Fixtures must not merely echo output generated by the system under test.

## Acceptance criteria

- [ ] Test oracle compares every handoff and source identity.
- [ ] Missing clinical review is explicitly identified as unverified.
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

- [E22-T2 · Exercise safety hazards and negative scenarios](../E22-Task-2-Exercise-safety-hazards-and-negative-scenarios/E22-Task-2.md)
- [E22-T4 · Implement clinical safety traceability matrix](../E22-Task-4-Implement-clinical-safety-traceability-matrix/E22-Task-4.md)
- [E39-T1 · Qualify full local district journey](../../E39-Production-readiness-and-approvals/E39-Task-1-Qualify-full-local-district-journey/E39-Task-1.md)
