# E16-T3 · Implement proxy and family permissions

[Plan](../../README.md) · [Tasks](../../Tasks.md) · [Contributor guide](../../Working-on-a-task.md) · [Architecture](../../Architecture.md) · [Decisions](../../Decisions.md) · [E16 · Patient portal and proxy access](../E16.md)

**Phase:** Local implementation and qualification · **Ownership:** `apps/patient` · **Kind:** integration

- [ ] Complete and verified

## Deliverable and implementation boundary

Model verified relationship, scope, expiry and revocation with age/capacity policy review.

This is an integration envelope for the original plan. Reuse detailed task implementations; do not independently rebuild their interfaces or duplicate modules. Deliver the remaining original scope and the joined behavior. Read the actual checkout first. The [architecture contract](../../Architecture.md) and [decision register](../../Decisions.md) are normative for this plan; a proposed module path is not a mandate to create redundant code.

## Readiness to start

- [E1-T3 · Build reproducible synthetic workspace](../../E1-District-scope-and-clinical-safety-foundations/E1-Task-3-Build-reproducible-synthetic-workspace/E1-Task-3.md) — Clean CPU-only VM runs repeatable synthetic tests without Docker.
- [E24-T4 · Define organizational accountability and care ownership](../../E24-Clinical-governance-and-interoperability-architecture/E24-Task-4-Define-organizational-accountability-and-care-ownership/E24-Task-4.md) — Referral transfer retains sender responsibility until accepted by named recipient.
- [E24-T5 · Define source-of-truth and provenance contracts](../../E24-Clinical-governance-and-interoperability-architecture/E24-Task-5-Define-source-of-truth-and-provenance-contracts/E24-Task-5.md) — External corrected lab result remains traceable to original and source system.

A verified contract or explicitly reviewed fixture is sufficient to start producer/consumer work where the implementation is not yet integrated. Record the fixture version and assumptions in your handoff. The start links above are hard prerequisites; integration links below must be real before completion.

## Integration prerequisites

- [E16-T2 · Implement appointment and communication journeys](../E16-Task-2-Implement-appointment-and-communication-journeys/E16-Task-2.md) — Patient requests appointment and receives acknowledged status.
- [E36-T1 · Implement patient-facing timeline projection](../../E36-Patient-portal-and-communication-safety/E36-Task-1-Implement-patient-facing-timeline-projection/E36-Task-1.md) — Patient sees released result and source plus correction notice.
- [E36-T2 · Implement result release and delayed disclosure policy](../../E36-Patient-portal-and-communication-safety/E36-Task-2-Implement-result-release-and-delayed-disclosure-policy/E36-Task-2.md) — Approved final result becomes visible under configured policy.
- [E36-T3 · Implement secure patient message routing](../../E36-Patient-portal-and-communication-safety/E36-Task-3-Implement-secure-patient-message-routing/E36-Task-3.md) — Patient query arrives at service inbox and response stored securely.
- [E36-T4 · Implement accessibility and language preferences](../../E36-Patient-portal-and-communication-safety/E36-Task-4-Implement-accessibility-and-language-preferences/E36-Task-4.md) — Screen reader navigates appointment and medication timeline.
- [E36-T5 · Implement communication and notification consent](../../E36-Patient-portal-and-communication-safety/E36-Task-5-Implement-communication-and-notification-consent/E36-Task-5.md) — Appointment reminder uses neutral SMS and private details in app.
- [E36-T6 · Implement patient correction request workflow](../../E36-Patient-portal-and-communication-safety/E36-Task-6-Implement-patient-correction-request-workflow/E36-Task-6.md) — Clinician responds with correction or explanation and audit.
- [E36-T7 · Implement patient export and portability](../../E36-Patient-portal-and-communication-safety/E36-Task-7-Implement-patient-export-and-portability/E36-Task-7.md) — Patient downloads own approved summary and documents.
- [E16-T4 · Implement proxy identity confirmation and reauthorization](../E16-Task-4-Implement-proxy-identity-confirmation-and-reauthorization/E16-Task-4.md) — Proxy sees approved appointment data only.

## Implementation and test procedure

1. Identify the public interface or local module this task owns. Translate the deliverable into a typed contract, explicit state transitions or a bounded algorithm as appropriate. Write an independently specified fixture for the worked example before coding; preserve its inputs and expected result.
2. Implement the stated behavior: Model verified relationship, scope, expiry and revocation with age/capacity policy review. Keep the public interface documented, error paths explicit, and code integrated into the actual product entry point or named test harness.
3. Run the positive scenario below; inspect durable output, state or observed behavior rather than merely checking a successful return. Run the failure scenario independently, verify prohibited side effects did not occur, and add regression coverage at the owning boundary.
4. Exercise the real integration prerequisites, run affected suites and compare the result to the reference journey. If this is a contract/proof task, publish the reviewed specification, fixtures, measured results and support limits; do not fabricate a production implementation.

## Worked example / independent oracle

**Input and expected result:** Authorized synthetic proxy sees only approved records.

**Boundary input and expected result:** Expired or inappropriate proxy cannot access confidential items.

Capture exact fixture data, commands, revision and expected versus observed result. Where the contract is not yet settled, record the decision in the decision register and update contract fixtures before downstream implementation. Fixtures must not merely echo output generated by the system under test.

## Acceptance criteria

- [ ] Authorized synthetic proxy sees only approved records.
- [ ] Expired or inappropriate proxy cannot access confidential items.
- [ ] Public contract, regression tests and error behavior are documented; actual integration prerequisites pass. Any unsupported capabilities remain visibly unsupported.
- [ ] The relevant [release criteria](../../Release-criteria.md) and threat/safety constraints are met or explicitly identified as unverified. Do not check completion based only on a mocked or unexecuted test.

## Related work and ownership

- [E36-T1 · Implement patient-facing timeline projection](../../E36-Patient-portal-and-communication-safety/E36-Task-1-Implement-patient-facing-timeline-projection/E36-Task-1.md)
- [E36-T2 · Implement result release and delayed disclosure policy](../../E36-Patient-portal-and-communication-safety/E36-Task-2-Implement-result-release-and-delayed-disclosure-policy/E36-Task-2.md)
- [E36-T3 · Implement secure patient message routing](../../E36-Patient-portal-and-communication-safety/E36-Task-3-Implement-secure-patient-message-routing/E36-Task-3.md)
- [E36-T4 · Implement accessibility and language preferences](../../E36-Patient-portal-and-communication-safety/E36-Task-4-Implement-accessibility-and-language-preferences/E36-Task-4.md)
- [E36-T5 · Implement communication and notification consent](../../E36-Patient-portal-and-communication-safety/E36-Task-5-Implement-communication-and-notification-consent/E36-Task-5.md)
- [E36-T6 · Implement patient correction request workflow](../../E36-Patient-portal-and-communication-safety/E36-Task-6-Implement-patient-correction-request-workflow/E36-Task-6.md)
- [E36-T7 · Implement patient export and portability](../../E36-Patient-portal-and-communication-safety/E36-Task-7-Implement-patient-export-and-portability/E36-Task-7.md)

Coordinate with the owners above if scope overlaps. Detailed engineering slices own their features; integration envelopes own compatibility and end-to-end evidence. A related-work link is not a hard dependency.

## Evidence and handoff

- Revision / review: _pending_
- Commands and fixture IDs: _pending_
- Positive and negative observed results: _pending_
- Integration evidence, unresolved limits, and changed contract versions: _pending_

### Direct dependants (start or completion)

- [E22-T1 · Build independent clinical journey truth set](../../E22-Clinical-verification-and-hazard-testing/E22-Task-1-Build-independent-clinical-journey-truth-set/E22-Task-1.md)
- [E39-T1 · Qualify full local district journey](../../E39-Production-readiness-and-approvals/E39-Task-1-Qualify-full-local-district-journey/E39-Task-1.md)
