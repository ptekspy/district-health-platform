# E5-T3 · Implement document and attachment storage

[Plan](../../README.md) · [Tasks](../../Tasks.md) · [Contributor guide](../../Working-on-a-task.md) · [Architecture](../../Architecture.md) · [Decisions](../../Decisions.md) · [E5 · Longitudinal patient record](../E5.md)

**Phase:** Local implementation and qualification · **Ownership:** `packages/record` · **Kind:** integration

- [ ] Complete and verified

## Deliverable and implementation boundary

Hash clinical documents, validate content type, control access and track source revisions.

This is an integration envelope for the original plan. Reuse detailed task implementations; do not independently rebuild their interfaces or duplicate modules. Deliver the remaining original scope and the joined behavior. Read the actual checkout first. The [architecture contract](../../Architecture.md) and [decision register](../../Decisions.md) are normative for this plan; a proposed module path is not a mandate to create redundant code.

## Readiness to start

- [E1-T3 · Build reproducible synthetic workspace](../../E1-District-scope-and-clinical-safety-foundations/E1-Task-3-Build-reproducible-synthetic-workspace/E1-Task-3.md) — Clean CPU-only VM runs repeatable synthetic tests without Docker.
- [E24-T4 · Define organizational accountability and care ownership](../../E24-Clinical-governance-and-interoperability-architecture/E24-Task-4-Define-organizational-accountability-and-care-ownership/E24-Task-4.md) — Referral transfer retains sender responsibility until accepted by named recipient.
- [E24-T5 · Define source-of-truth and provenance contracts](../../E24-Clinical-governance-and-interoperability-architecture/E24-Task-5-Define-source-of-truth-and-provenance-contracts/E24-Task-5.md) — External corrected lab result remains traceable to original and source system.

A verified contract or explicitly reviewed fixture is sufficient to start producer/consumer work where the implementation is not yet integrated. Record the fixture version and assumptions in your handoff. The start links above are hard prerequisites; integration links below must be real before completion.

## Integration prerequisites

- [E5-T2 · Implement clinical summary projection](../E5-Task-2-Implement-clinical-summary-projection/E5-Task-2.md) — Clinician views unified synthetic record and drills into source.
- [E28-T1 · Implement clinical resource version history](../../E28-Shared-care-record-and-clinical-event-backbone/E28-Task-1-Implement-clinical-resource-version-history/E28-Task-1.md) — Corrected diagnosis retains original and corrected versions.
- [E28-T2 · Implement longitudinal timeline projection](../../E28-Shared-care-record-and-clinical-event-backbone/E28-Task-2-Implement-longitudinal-timeline-projection/E28-Task-2.md) — Delayed result appears at effective event date with arrival time distinct.
- [E28-T3 · Implement problem and diagnosis status model](../../E28-Shared-care-record-and-clinical-event-backbone/E28-Task-3-Implement-problem-and-diagnosis-status-model/E28-Task-3.md) — Resolved condition remains historical but not active summary.
- [E28-T4 · Implement allergy and intolerance model](../../E28-Shared-care-record-and-clinical-event-backbone/E28-Task-4-Implement-allergy-and-intolerance-model/E28-Task-4.md) — Known allergy and no-known-allergy assertion from different dates both traceable.
- [E28-T5 · Implement medication history projection](../../E28-Shared-care-record-and-clinical-event-backbone/E28-Task-5-Implement-medication-history-projection/E28-Task-5.md) — Hospital prescription and pharmacy partial dispense remain separate states.
- [E28-T8 · Implement document search and source trace](../../E28-Shared-care-record-and-clinical-event-backbone/E28-Task-8-Implement-document-search-and-source-trace/E28-Task-8.md) — Clinician finds discharge report and originating hospital revision.
- [E5-T4 · Implement clinical summary freshness metadata](../E5-Task-4-Implement-clinical-summary-freshness-metadata/E5-Task-4.md) — Missing source feed visible as incomplete summary.

## Implementation and test procedure

1. Identify the public interface or local module this task owns. Translate the deliverable into a typed contract, explicit state transitions or a bounded algorithm as appropriate. Write an independently specified fixture for the worked example before coding; preserve its inputs and expected result.
2. Implement the stated behavior: Hash clinical documents, validate content type, control access and track source revisions. Keep the public interface documented, error paths explicit, and code integrated into the actual product entry point or named test harness.
3. Run the positive scenario below; inspect durable output, state or observed behavior rather than merely checking a successful return. Run the failure scenario independently, verify prohibited side effects did not occur, and add regression coverage at the owning boundary.
4. Exercise the real integration prerequisites, run affected suites and compare the result to the reference journey. If this is a contract/proof task, publish the reviewed specification, fixtures, measured results and support limits; do not fabricate a production implementation.

## Worked example / independent oracle

**Input and expected result:** Discharge document opens only for authorized users with matching patient ID.

**Boundary input and expected result:** Corrupt or mismatched attachment cannot enter clinical summary.

Capture exact fixture data, commands, revision and expected versus observed result. Where the contract is not yet settled, record the decision in the decision register and update contract fixtures before downstream implementation. Fixtures must not merely echo output generated by the system under test.

## Acceptance criteria

- [ ] Discharge document opens only for authorized users with matching patient ID.
- [ ] Corrupt or mismatched attachment cannot enter clinical summary.
- [ ] Public contract, regression tests and error behavior are documented; actual integration prerequisites pass. Any unsupported capabilities remain visibly unsupported.
- [ ] The relevant [release criteria](../../Release-criteria.md) and threat/safety constraints are met or explicitly identified as unverified. Do not check completion based only on a mocked or unexecuted test.

## Related work and ownership

- [E28-T1 · Implement clinical resource version history](../../E28-Shared-care-record-and-clinical-event-backbone/E28-Task-1-Implement-clinical-resource-version-history/E28-Task-1.md)
- [E28-T2 · Implement longitudinal timeline projection](../../E28-Shared-care-record-and-clinical-event-backbone/E28-Task-2-Implement-longitudinal-timeline-projection/E28-Task-2.md)
- [E28-T3 · Implement problem and diagnosis status model](../../E28-Shared-care-record-and-clinical-event-backbone/E28-Task-3-Implement-problem-and-diagnosis-status-model/E28-Task-3.md)
- [E28-T4 · Implement allergy and intolerance model](../../E28-Shared-care-record-and-clinical-event-backbone/E28-Task-4-Implement-allergy-and-intolerance-model/E28-Task-4.md)
- [E28-T5 · Implement medication history projection](../../E28-Shared-care-record-and-clinical-event-backbone/E28-Task-5-Implement-medication-history-projection/E28-Task-5.md)
- [E28-T8 · Implement document search and source trace](../../E28-Shared-care-record-and-clinical-event-backbone/E28-Task-8-Implement-document-search-and-source-trace/E28-Task-8.md)

Coordinate with the owners above if scope overlaps. Detailed engineering slices own their features; integration envelopes own compatibility and end-to-end evidence. A related-work link is not a hard dependency.

## Evidence and handoff

- Revision / review: _pending_
- Commands and fixture IDs: _pending_
- Positive and negative observed results: _pending_
- Integration evidence, unresolved limits, and changed contract versions: _pending_

### Direct dependants (start or completion)

- [E7-T1 · Model consent and lawful access policy](../../E7-Consent-confidentiality-and-information-governance/E7-Task-1-Model-consent-and-lawful-access-policy/E7-Task-1.md)
- [E8-T1 · Implement encounter lifecycle](../../E8-Clinical-encounter-and-GP-workflow/E8-Task-1-Implement-encounter-lifecycle/E8-Task-1.md)
- [E15-T1 · Implement imaging order and report metadata](../../E15-Imaging-and-external-documents/E15-Task-1-Implement-imaging-order-and-report-metadata/E15-Task-1.md)
- [E21-T1 · Define safe downtime workflows](../../E21-Downtime-continuity-and-recovery/E21-Task-1-Define-safe-downtime-workflows/E21-Task-1.md)
- [E39-T1 · Qualify full local district journey](../../E39-Production-readiness-and-approvals/E39-Task-1-Qualify-full-local-district-journey/E39-Task-1.md)
