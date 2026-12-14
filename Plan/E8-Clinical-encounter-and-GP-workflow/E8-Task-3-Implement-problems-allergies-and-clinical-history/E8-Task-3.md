# E8-T3 · Implement problems allergies and clinical history

[Plan](../../README.md) · [Tasks](../../Tasks.md) · [Contributor guide](../../Working-on-a-task.md) · [Architecture](../../Architecture.md) · [Decisions](../../Decisions.md) · [E8 · Clinical encounter and GP workflow](../E8.md)

**Phase:** Local implementation and qualification · **Ownership:** `apps/clinical,packages/encounter` · **Kind:** integration

- [ ] Complete and verified

## Deliverable and implementation boundary

Record coded issues, severity, uncertainty, active status and explicit review provenance.

This is an integration envelope for the original plan. Reuse detailed task implementations; do not independently rebuild their interfaces or duplicate modules. Deliver the remaining original scope and the joined behavior. Read the actual checkout first. The [architecture contract](../../Architecture.md) and [decision register](../../Decisions.md) are normative for this plan; a proposed module path is not a mandate to create redundant code.

## Readiness to start

- [E1-T3 · Build reproducible synthetic workspace](../../E1-District-scope-and-clinical-safety-foundations/E1-Task-3-Build-reproducible-synthetic-workspace/E1-Task-3.md) — Clean CPU-only VM runs repeatable synthetic tests without Docker.
- [E24-T4 · Define organizational accountability and care ownership](../../E24-Clinical-governance-and-interoperability-architecture/E24-Task-4-Define-organizational-accountability-and-care-ownership/E24-Task-4.md) — Referral transfer retains sender responsibility until accepted by named recipient.
- [E24-T5 · Define source-of-truth and provenance contracts](../../E24-Clinical-governance-and-interoperability-architecture/E24-Task-5-Define-source-of-truth-and-provenance-contracts/E24-Task-5.md) — External corrected lab result remains traceable to original and source system.

A verified contract or explicitly reviewed fixture is sufficient to start producer/consumer work where the implementation is not yet integrated. Record the fixture version and assumptions in your handoff. The start links above are hard prerequisites; integration links below must be real before completion.

## Integration prerequisites

- [E8-T2 · Implement structured consultation documentation](../E8-Task-2-Implement-structured-consultation-documentation/E8-Task-2.md) — Clinician signs a synthetic note and creates linked care task.
- [E29-T1 · Implement GP registration and list management](../../E29-Primary-care-native-clinical-workflows/E29-Task-1-Implement-GP-registration-and-list-management/E29-Task-1.md) — Patient changes practice with historical registrations preserved.
- [E29-T2 · Implement consultation appointment-to-encounter flow](../../E29-Primary-care-native-clinical-workflows/E29-Task-2-Implement-consultation-appointment-to-encounter-flow/E29-Task-2.md) — Attended appointment opens consultation and signed note.
- [E29-T3 · Implement structured note authoring and signing](../../E29-Primary-care-native-clinical-workflows/E29-Task-3-Implement-structured-note-authoring-and-signing/E29-Task-3.md) — Clinician signs note and later adds dated amendment.
- [E29-T4 · Implement repeat prescription request workflow](../../E29-Primary-care-native-clinical-workflows/E29-Task-4-Implement-repeat-prescription-request-workflow/E29-Task-4.md) — Repeat request creates authorized prescription only after clinician review.
- [E29-T5 · Implement chronic disease review registry](../../E29-Primary-care-native-clinical-workflows/E29-Task-5-Implement-chronic-disease-review-registry/E29-Task-5.md) — Synthetic eligible patient receives review task and completed assessment.
- [E29-T6 · Implement immunisation record and schedule review](../../E29-Primary-care-native-clinical-workflows/E29-Task-6-Implement-immunisation-record-and-schedule-review/E29-Task-6.md) — Completed vaccination remains separate from planned dose.
- [E29-T7 · Implement screening invitation and follow-up](../../E29-Primary-care-native-clinical-workflows/E29-Task-7-Implement-screening-invitation-and-follow-up/E29-Task-7.md) — Missed screening invitation triggers reviewed follow-up queue.
- [E29-T8 · Implement home visit and community task coordination](../../E29-Primary-care-native-clinical-workflows/E29-Task-8-Implement-home-visit-and-community-task-coordination/E29-Task-8.md) — Community clinician accepts task and GP sees status.
- [E29-T9 · Implement primary-care inbox and safety netting](../../E29-Primary-care-native-clinical-workflows/E29-Task-9-Implement-primary-care-inbox-and-safety-netting/E29-Task-9.md) — Critical result reaches responsible clinician and cover if absent.
- [E8-T4 · Implement clinical note template versioning](../E8-Task-4-Implement-clinical-note-template-versioning/E8-Task-4.md) — Old signed note retains template revision after update.

## Implementation and test procedure

1. Identify the public interface or local module this task owns. Translate the deliverable into a typed contract, explicit state transitions or a bounded algorithm as appropriate. Write an independently specified fixture for the worked example before coding; preserve its inputs and expected result.
2. Implement the stated behavior: Record coded issues, severity, uncertainty, active status and explicit review provenance. Keep the public interface documented, error paths explicit, and code integrated into the actual product entry point or named test harness.
3. Run the positive scenario below; inspect durable output, state or observed behavior rather than merely checking a successful return. Run the failure scenario independently, verify prohibited side effects did not occur, and add regression coverage at the owning boundary.
4. Exercise the real integration prerequisites, run affected suites and compare the result to the reference journey. If this is a contract/proof task, publish the reviewed specification, fixtures, measured results and support limits; do not fabricate a production implementation.

## Worked example / independent oracle

**Input and expected result:** Patient summary distinguishes verified allergy from unconfirmed report.

**Boundary input and expected result:** Conflicting allergy information triggers clinician review, not automatic dismissal.

Capture exact fixture data, commands, revision and expected versus observed result. Where the contract is not yet settled, record the decision in the decision register and update contract fixtures before downstream implementation. Fixtures must not merely echo output generated by the system under test.

## Acceptance criteria

- [ ] Patient summary distinguishes verified allergy from unconfirmed report.
- [ ] Conflicting allergy information triggers clinician review, not automatic dismissal.
- [ ] Public contract, regression tests and error behavior are documented; actual integration prerequisites pass. Any unsupported capabilities remain visibly unsupported.
- [ ] The relevant [release criteria](../../Release-criteria.md) and threat/safety constraints are met or explicitly identified as unverified. Do not check completion based only on a mocked or unexecuted test.

## Related work and ownership

- [E29-T1 · Implement GP registration and list management](../../E29-Primary-care-native-clinical-workflows/E29-Task-1-Implement-GP-registration-and-list-management/E29-Task-1.md)
- [E29-T2 · Implement consultation appointment-to-encounter flow](../../E29-Primary-care-native-clinical-workflows/E29-Task-2-Implement-consultation-appointment-to-encounter-flow/E29-Task-2.md)
- [E29-T3 · Implement structured note authoring and signing](../../E29-Primary-care-native-clinical-workflows/E29-Task-3-Implement-structured-note-authoring-and-signing/E29-Task-3.md)
- [E29-T4 · Implement repeat prescription request workflow](../../E29-Primary-care-native-clinical-workflows/E29-Task-4-Implement-repeat-prescription-request-workflow/E29-Task-4.md)
- [E29-T5 · Implement chronic disease review registry](../../E29-Primary-care-native-clinical-workflows/E29-Task-5-Implement-chronic-disease-review-registry/E29-Task-5.md)
- [E29-T6 · Implement immunisation record and schedule review](../../E29-Primary-care-native-clinical-workflows/E29-Task-6-Implement-immunisation-record-and-schedule-review/E29-Task-6.md)
- [E29-T7 · Implement screening invitation and follow-up](../../E29-Primary-care-native-clinical-workflows/E29-Task-7-Implement-screening-invitation-and-follow-up/E29-Task-7.md)
- [E29-T8 · Implement home visit and community task coordination](../../E29-Primary-care-native-clinical-workflows/E29-Task-8-Implement-home-visit-and-community-task-coordination/E29-Task-8.md)
- [E29-T9 · Implement primary-care inbox and safety netting](../../E29-Primary-care-native-clinical-workflows/E29-Task-9-Implement-primary-care-inbox-and-safety-netting/E29-Task-9.md)

Coordinate with the owners above if scope overlaps. Detailed engineering slices own their features; integration envelopes own compatibility and end-to-end evidence. A related-work link is not a hard dependency.

## Evidence and handoff

- Revision / review: _pending_
- Commands and fixture IDs: _pending_
- Positive and negative observed results: _pending_
- Integration evidence, unresolved limits, and changed contract versions: _pending_

### Direct dependants (start or completion)

- [E9-T1 · Implement referral creation and triage](../../E9-Referrals-and-care-coordination/E9-Task-1-Implement-referral-creation-and-triage/E9-Task-1.md)
- [E11-T1 · Implement admission transfer discharge states](../../E11-Hospital-admissions-and-ward-operations/E11-Task-1-Implement-admission-transfer-discharge-states/E11-Task-1.md)
- [E12-T1 · Implement medication and dose representation](../../E12-Medication-and-prescribing-workflow/E12-Task-1-Implement-medication-and-dose-representation/E12-Task-1.md)
- [E14-T1 · Implement order and specimen tracking](../../E14-Laboratory-and-diagnostic-results/E14-Task-1-Implement-order-and-specimen-tracking/E14-Task-1.md)
- [E22-T1 · Build independent clinical journey truth set](../../E22-Clinical-verification-and-hazard-testing/E22-Task-1-Build-independent-clinical-journey-truth-set/E22-Task-1.md)
- [E39-T1 · Qualify full local district journey](../../E39-Production-readiness-and-approvals/E39-Task-1-Qualify-full-local-district-journey/E39-Task-1.md)
