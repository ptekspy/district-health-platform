# E11-T3 · Implement discharge planning

[Plan](../../README.md) · [Tasks](../../Tasks.md) · [Contributor guide](../../Working-on-a-task.md) · [Architecture](../../Architecture.md) · [Decisions](../../Decisions.md) · [E11 · Hospital admissions and ward operations](../E11.md)

**Phase:** Local implementation and qualification · **Ownership:** `packages/admissions,apps/hospital` · **Kind:** integration

- [ ] Complete and verified

## Deliverable and implementation boundary

Record clinician-reviewed discharge criteria, instructions, meds and follow-up ownership.

This is an integration envelope for the original plan. Reuse detailed task implementations; do not independently rebuild their interfaces or duplicate modules. Deliver the remaining original scope and the joined behavior. Read the actual checkout first. The [architecture contract](../../Architecture.md) and [decision register](../../Decisions.md) are normative for this plan; a proposed module path is not a mandate to create redundant code.

## Readiness to start

- [E1-T3 · Build reproducible synthetic workspace](../../E1-District-scope-and-clinical-safety-foundations/E1-Task-3-Build-reproducible-synthetic-workspace/E1-Task-3.md) — Clean CPU-only VM runs repeatable synthetic tests without Docker.
- [E24-T4 · Define organizational accountability and care ownership](../../E24-Clinical-governance-and-interoperability-architecture/E24-Task-4-Define-organizational-accountability-and-care-ownership/E24-Task-4.md) — Referral transfer retains sender responsibility until accepted by named recipient.
- [E24-T5 · Define source-of-truth and provenance contracts](../../E24-Clinical-governance-and-interoperability-architecture/E24-Task-5-Define-source-of-truth-and-provenance-contracts/E24-Task-5.md) — External corrected lab result remains traceable to original and source system.

A verified contract or explicitly reviewed fixture is sufficient to start producer/consumer work where the implementation is not yet integrated. Record the fixture version and assumptions in your handoff. The start links above are hard prerequisites; integration links below must be real before completion.

## Integration prerequisites

- [E11-T2 · Implement ward task and handover views](../E11-Task-2-Implement-ward-task-and-handover-views/E11-Task-2.md) — Incoming team acknowledges handover with outstanding tasks visible.
- [E32-T1 · Implement emergency department registration and triage capture](../../E32-Hospital-patient-administration-and-inpatient-workflows/E32-Task-1-Implement-emergency-department-registration-and-triage-capture/E32-Task-1.md) — Unknown patient receives temporary record later reconciled by authorized staff.
- [E32-T2 · Implement admission and encounter hierarchy](../../E32-Hospital-patient-administration-and-inpatient-workflows/E32-Task-2-Implement-admission-and-encounter-hierarchy/E32-Task-2.md) — ED visit transitions to inpatient stay with provenance.
- [E32-T3 · Implement bed and ward assignment](../../E32-Hospital-patient-administration-and-inpatient-workflows/E32-Task-3-Implement-bed-and-ward-assignment/E32-Task-3.md) — Atomic ward transfer frees old bed and occupies new bed.
- [E32-T4 · Implement transfer and responsibility acceptance](../../E32-Hospital-patient-administration-and-inpatient-workflows/E32-Task-4-Implement-transfer-and-responsibility-acceptance/E32-Task-4.md) — Ward B accepts patient and tasks transfer per explicit policy.
- [E32-T5 · Implement observations and vital sign capture](../../E32-Hospital-patient-administration-and-inpatient-workflows/E32-Task-5-Implement-observations-and-vital-sign-capture/E32-Task-5.md) — Repeated blood pressure observations display chronological source and units.
- [E32-T6 · Implement nursing task and shift handover](../../E32-Hospital-patient-administration-and-inpatient-workflows/E32-Task-6-Implement-nursing-task-and-shift-handover/E32-Task-6.md) — Open observation task remains visible to next shift.
- [E32-T7 · Implement procedure and theatre scheduling module](../../E32-Hospital-patient-administration-and-inpatient-workflows/E32-Task-7-Implement-procedure-and-theatre-scheduling-module/E32-Task-7.md) — Synthetic procedure reserves resources and records checklist completion.
- [E32-T8 · Implement inpatient medication administration recording](../../E32-Hospital-patient-administration-and-inpatient-workflows/E32-Task-8-Implement-inpatient-medication-administration-recording/E32-Task-8.md) — Nurse records actual dose linked to active order.
- [E32-T9 · Implement discharge planning and readiness checklist](../../E32-Hospital-patient-administration-and-inpatient-workflows/E32-Task-9-Implement-discharge-planning-and-readiness-checklist/E32-Task-9.md) — Discharge planning tracks all outstanding actions with ownership.
- [E32-T10 · Implement discharge summary composition and delivery](../../E32-Hospital-patient-administration-and-inpatient-workflows/E32-Task-10-Implement-discharge-summary-composition-and-delivery/E32-Task-10.md) — GP receives versioned summary and acknowledges receipt.
- [E11-T4 · Implement hospital emergency patient temporary ID resolution](../E11-Task-4-Implement-hospital-emergency-patient-temporary-ID-resolution/E11-Task-4.md) — Temporary episode reconciles to verified patient after authorized approval.

## Implementation and test procedure

1. Identify the public interface or local module this task owns. Translate the deliverable into a typed contract, explicit state transitions or a bounded algorithm as appropriate. Write an independently specified fixture for the worked example before coding; preserve its inputs and expected result.
2. Implement the stated behavior: Record clinician-reviewed discharge criteria, instructions, meds and follow-up ownership. Keep the public interface documented, error paths explicit, and code integrated into the actual product entry point or named test harness.
3. Run the positive scenario below; inspect durable output, state or observed behavior rather than merely checking a successful return. Run the failure scenario independently, verify prohibited side effects did not occur, and add regression coverage at the owning boundary.
4. Exercise the real integration prerequisites, run affected suites and compare the result to the reference journey. If this is a contract/proof task, publish the reviewed specification, fixtures, measured results and support limits; do not fabricate a production implementation.

## Worked example / independent oracle

**Input and expected result:** Discharge summary reaches GP and patient with follow-up tasks.

**Boundary input and expected result:** Missing mandatory sign-off or unresolved medication conflict blocks finalization.

Capture exact fixture data, commands, revision and expected versus observed result. Where the contract is not yet settled, record the decision in the decision register and update contract fixtures before downstream implementation. Fixtures must not merely echo output generated by the system under test.

## Acceptance criteria

- [ ] Discharge summary reaches GP and patient with follow-up tasks.
- [ ] Missing mandatory sign-off or unresolved medication conflict blocks finalization.
- [ ] Public contract, regression tests and error behavior are documented; actual integration prerequisites pass. Any unsupported capabilities remain visibly unsupported.
- [ ] The relevant [release criteria](../../Release-criteria.md) and threat/safety constraints are met or explicitly identified as unverified. Do not check completion based only on a mocked or unexecuted test.

## Related work and ownership

- [E32-T1 · Implement emergency department registration and triage capture](../../E32-Hospital-patient-administration-and-inpatient-workflows/E32-Task-1-Implement-emergency-department-registration-and-triage-capture/E32-Task-1.md)
- [E32-T2 · Implement admission and encounter hierarchy](../../E32-Hospital-patient-administration-and-inpatient-workflows/E32-Task-2-Implement-admission-and-encounter-hierarchy/E32-Task-2.md)
- [E32-T3 · Implement bed and ward assignment](../../E32-Hospital-patient-administration-and-inpatient-workflows/E32-Task-3-Implement-bed-and-ward-assignment/E32-Task-3.md)
- [E32-T4 · Implement transfer and responsibility acceptance](../../E32-Hospital-patient-administration-and-inpatient-workflows/E32-Task-4-Implement-transfer-and-responsibility-acceptance/E32-Task-4.md)
- [E32-T5 · Implement observations and vital sign capture](../../E32-Hospital-patient-administration-and-inpatient-workflows/E32-Task-5-Implement-observations-and-vital-sign-capture/E32-Task-5.md)
- [E32-T6 · Implement nursing task and shift handover](../../E32-Hospital-patient-administration-and-inpatient-workflows/E32-Task-6-Implement-nursing-task-and-shift-handover/E32-Task-6.md)
- [E32-T7 · Implement procedure and theatre scheduling module](../../E32-Hospital-patient-administration-and-inpatient-workflows/E32-Task-7-Implement-procedure-and-theatre-scheduling-module/E32-Task-7.md)
- [E32-T8 · Implement inpatient medication administration recording](../../E32-Hospital-patient-administration-and-inpatient-workflows/E32-Task-8-Implement-inpatient-medication-administration-recording/E32-Task-8.md)
- [E32-T9 · Implement discharge planning and readiness checklist](../../E32-Hospital-patient-administration-and-inpatient-workflows/E32-Task-9-Implement-discharge-planning-and-readiness-checklist/E32-Task-9.md)
- [E32-T10 · Implement discharge summary composition and delivery](../../E32-Hospital-patient-administration-and-inpatient-workflows/E32-Task-10-Implement-discharge-summary-composition-and-delivery/E32-Task-10.md)

Coordinate with the owners above if scope overlaps. Detailed engineering slices own their features; integration envelopes own compatibility and end-to-end evidence. A related-work link is not a hard dependency.

## Evidence and handoff

- Revision / review: _pending_
- Commands and fixture IDs: _pending_
- Positive and negative observed results: _pending_
- Integration evidence, unresolved limits, and changed contract versions: _pending_

### Direct dependants (start or completion)

- [E12-T1 · Implement medication and dose representation](../../E12-Medication-and-prescribing-workflow/E12-Task-1-Implement-medication-and-dose-representation/E12-Task-1.md)
- [E19-T1 · Implement service operations dashboards](../../E19-Clinical-operations-and-reporting/E19-Task-1-Implement-service-operations-dashboards/E19-Task-1.md)
- [E22-T1 · Build independent clinical journey truth set](../../E22-Clinical-verification-and-hazard-testing/E22-Task-1-Build-independent-clinical-journey-truth-set/E22-Task-1.md)
- [E39-T1 · Qualify full local district journey](../../E39-Production-readiness-and-approvals/E39-Task-1-Qualify-full-local-district-journey/E39-Task-1.md)
