# E10-T3 · Implement waitlist and operational visibility

[Plan](../../README.md) · [Tasks](../../Tasks.md) · [Contributor guide](../../Working-on-a-task.md) · [Architecture](../../Architecture.md) · [Decisions](../../Decisions.md) · [E10 · Appointments and scheduling](../E10.md)

**Phase:** Local implementation and qualification · **Ownership:** `packages/scheduling` · **Kind:** integration

- [ ] Complete and verified

## Deliverable and implementation boundary

Expose chronological and approved priority policy, no algorithmic clinical triage.

This is an integration envelope for the original plan. Reuse detailed task implementations; do not independently rebuild their interfaces or duplicate modules. Deliver the remaining original scope and the joined behavior. Read the actual checkout first. The [architecture contract](../../Architecture.md) and [decision register](../../Decisions.md) are normative for this plan; a proposed module path is not a mandate to create redundant code.

## Readiness to start

- [E1-T3 · Build reproducible synthetic workspace](../../E1-District-scope-and-clinical-safety-foundations/E1-Task-3-Build-reproducible-synthetic-workspace/E1-Task-3.md) — Clean CPU-only VM runs repeatable synthetic tests without Docker.
- [E24-T4 · Define organizational accountability and care ownership](../../E24-Clinical-governance-and-interoperability-architecture/E24-Task-4-Define-organizational-accountability-and-care-ownership/E24-Task-4.md) — Referral transfer retains sender responsibility until accepted by named recipient.
- [E24-T5 · Define source-of-truth and provenance contracts](../../E24-Clinical-governance-and-interoperability-architecture/E24-Task-5-Define-source-of-truth-and-provenance-contracts/E24-Task-5.md) — External corrected lab result remains traceable to original and source system.

A verified contract or explicitly reviewed fixture is sufficient to start producer/consumer work where the implementation is not yet integrated. Record the fixture version and assumptions in your handoff. The start links above are hard prerequisites; integration links below must be real before completion.

## Integration prerequisites

- [E10-T2 · Implement booking reschedule and cancellation](../E10-Task-2-Implement-booking-reschedule-and-cancellation/E10-Task-2.md) — Patient reschedules and both teams see updated appointment.
- [E31-T1 · Implement resource and service calendars](../../E31-Appointment-and-capacity-management/E31-Task-1-Implement-resource-and-service-calendars/E31-Task-1.md) — Appointment requiring clinician and room finds intersection.
- [E31-T2 · Implement atomic booking and slot holds](../../E31-Appointment-and-capacity-management/E31-Task-2-Implement-atomic-booking-and-slot-holds/E31-Task-2.md) — Two callers competing for last slot yield one booking.
- [E31-T3 · Implement reschedule and cancellation policies](../../E31-Appointment-and-capacity-management/E31-Task-3-Implement-reschedule-and-cancellation-policies/E31-Task-3.md) — Reschedule changes all resources atomically and retains history.
- [E31-T4 · Implement waiting list and priority review](../../E31-Appointment-and-capacity-management/E31-Task-4-Implement-waiting-list-and-priority-review/E31-Task-4.md) — Reviewer sees ordered synthetic waitlist with reasons.
- [E31-T5 · Implement attendance and nonattendance workflow](../../E31-Appointment-and-capacity-management/E31-Task-5-Implement-attendance-and-nonattendance-workflow/E31-Task-5.md) — Missed appointment creates configured follow-up task.
- [E31-T6 · Implement patient booking and accessibility controls](../../E31-Appointment-and-capacity-management/E31-Task-6-Implement-patient-booking-and-accessibility-controls/E31-Task-6.md) — Patient books authorized follow-up without staff-only details.
- [E10-T4 · Implement appointment reminder delivery audit](../E10-Task-4-Implement-appointment-reminder-delivery-audit/E10-Task-4.md) — Reminder sent according to consent with neutral content.

## Implementation and test procedure

1. Identify the public interface or local module this task owns. Translate the deliverable into a typed contract, explicit state transitions or a bounded algorithm as appropriate. Write an independently specified fixture for the worked example before coding; preserve its inputs and expected result.
2. Implement the stated behavior: Expose chronological and approved priority policy, no algorithmic clinical triage. Keep the public interface documented, error paths explicit, and code integrated into the actual product entry point or named test harness.
3. Run the positive scenario below; inspect durable output, state or observed behavior rather than merely checking a successful return. Run the failure scenario independently, verify prohibited side effects did not occur, and add regression coverage at the owning boundary.
4. Exercise the real integration prerequisites, run affected suites and compare the result to the reference journey. If this is a contract/proof task, publish the reviewed specification, fixtures, measured results and support limits; do not fabricate a production implementation.

## Worked example / independent oracle

**Input and expected result:** Authorized coordinator finds eligible available slots and confirms choice.

**Boundary input and expected result:** No automated change to clinical urgency or unjustified prioritization.

Capture exact fixture data, commands, revision and expected versus observed result. Where the contract is not yet settled, record the decision in the decision register and update contract fixtures before downstream implementation. Fixtures must not merely echo output generated by the system under test.

## Acceptance criteria

- [ ] Authorized coordinator finds eligible available slots and confirms choice.
- [ ] No automated change to clinical urgency or unjustified prioritization.
- [ ] Public contract, regression tests and error behavior are documented; actual integration prerequisites pass. Any unsupported capabilities remain visibly unsupported.
- [ ] The relevant [release criteria](../../Release-criteria.md) and threat/safety constraints are met or explicitly identified as unverified. Do not check completion based only on a mocked or unexecuted test.

## Related work and ownership

- [E31-T1 · Implement resource and service calendars](../../E31-Appointment-and-capacity-management/E31-Task-1-Implement-resource-and-service-calendars/E31-Task-1.md)
- [E31-T2 · Implement atomic booking and slot holds](../../E31-Appointment-and-capacity-management/E31-Task-2-Implement-atomic-booking-and-slot-holds/E31-Task-2.md)
- [E31-T3 · Implement reschedule and cancellation policies](../../E31-Appointment-and-capacity-management/E31-Task-3-Implement-reschedule-and-cancellation-policies/E31-Task-3.md)
- [E31-T4 · Implement waiting list and priority review](../../E31-Appointment-and-capacity-management/E31-Task-4-Implement-waiting-list-and-priority-review/E31-Task-4.md)
- [E31-T5 · Implement attendance and nonattendance workflow](../../E31-Appointment-and-capacity-management/E31-Task-5-Implement-attendance-and-nonattendance-workflow/E31-Task-5.md)
- [E31-T6 · Implement patient booking and accessibility controls](../../E31-Appointment-and-capacity-management/E31-Task-6-Implement-patient-booking-and-accessibility-controls/E31-Task-6.md)

Coordinate with the owners above if scope overlaps. Detailed engineering slices own their features; integration envelopes own compatibility and end-to-end evidence. A related-work link is not a hard dependency.

## Evidence and handoff

- Revision / review: _pending_
- Commands and fixture IDs: _pending_
- Positive and negative observed results: _pending_
- Integration evidence, unresolved limits, and changed contract versions: _pending_

### Direct dependants (start or completion)

- [E11-T1 · Implement admission transfer discharge states](../../E11-Hospital-admissions-and-ward-operations/E11-Task-1-Implement-admission-transfer-discharge-states/E11-Task-1.md)
- [E16-T1 · Implement accessible patient timeline](../../E16-Patient-portal-and-proxy-access/E16-Task-1-Implement-accessible-patient-timeline/E16-Task-1.md)
- [E19-T1 · Implement service operations dashboards](../../E19-Clinical-operations-and-reporting/E19-Task-1-Implement-service-operations-dashboards/E19-Task-1.md)
- [E22-T1 · Build independent clinical journey truth set](../../E22-Clinical-verification-and-hazard-testing/E22-Task-1-Build-independent-clinical-journey-truth-set/E22-Task-1.md)
- [E39-T1 · Qualify full local district journey](../../E39-Production-readiness-and-approvals/E39-Task-1-Qualify-full-local-district-journey/E39-Task-1.md)
