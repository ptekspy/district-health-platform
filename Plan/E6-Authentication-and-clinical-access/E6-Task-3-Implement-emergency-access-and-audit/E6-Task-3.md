# E6-T3 · Implement emergency access and audit

[Plan](../../README.md) · [Tasks](../../Tasks.md) · [Contributor guide](../../Working-on-a-task.md) · [Architecture](../../Architecture.md) · [Decisions](../../Decisions.md) · [E6 · Authentication and clinical access](../E6.md)

**Phase:** Local implementation and qualification · **Ownership:** `packages/auth` · **Kind:** integration

- [ ] Complete and verified

## Deliverable and implementation boundary

Provide tightly controlled break-glass reason, time limit, notification and review.

This is an integration envelope for the original plan. Reuse detailed task implementations; do not independently rebuild their interfaces or duplicate modules. Deliver the remaining original scope and the joined behavior. Read the actual checkout first. The [architecture contract](../../Architecture.md) and [decision register](../../Decisions.md) are normative for this plan; a proposed module path is not a mandate to create redundant code.

## Readiness to start

- [E1-T3 · Build reproducible synthetic workspace](../../E1-District-scope-and-clinical-safety-foundations/E1-Task-3-Build-reproducible-synthetic-workspace/E1-Task-3.md) — Clean CPU-only VM runs repeatable synthetic tests without Docker.
- [E24-T4 · Define organizational accountability and care ownership](../../E24-Clinical-governance-and-interoperability-architecture/E24-Task-4-Define-organizational-accountability-and-care-ownership/E24-Task-4.md) — Referral transfer retains sender responsibility until accepted by named recipient.
- [E24-T5 · Define source-of-truth and provenance contracts](../../E24-Clinical-governance-and-interoperability-architecture/E24-Task-5-Define-source-of-truth-and-provenance-contracts/E24-Task-5.md) — External corrected lab result remains traceable to original and source system.

A verified contract or explicitly reviewed fixture is sufficient to start producer/consumer work where the implementation is not yet integrated. Record the fixture version and assumptions in your handoff. The start links above are hard prerequisites; integration links below must be real before completion.

## Integration prerequisites

- [E6-T2 · Implement role and relationship-based authorization](../E6-Task-2-Implement-role-and-relationship-based-authorization/E6-Task-2.md) — GP can access assigned patient; pharmacy sees only permitted medication context.
- [E27-T1 · Implement clinical relationship policy](../../E27-Clinical-access-confidentiality-and-patient-rights/E27-Task-1-Implement-clinical-relationship-policy/E27-Task-1.md) — Clinician with active assignment can read necessary patient record.
- [E27-T4 · Implement emergency break-glass workflow](../../E27-Clinical-access-confidentiality-and-patient-rights/E27-Task-4-Implement-emergency-break-glass-workflow/E27-Task-4.md) — Emergency synthetic access succeeds only with authorized role and creates review event.
- [E27-T5 · Implement staff role and affiliation revocation](../../E27-Clinical-access-confidentiality-and-patient-rights/E27-Task-5-Implement-staff-role-and-affiliation-revocation/E27-Task-5.md) — Departed clinician loses access and tasks reassigned by authorized manager.
- [E6-T4 · Implement staff sign-in and session context](../E6-Task-4-Implement-staff-sign-in-and-session-context/E6-Task-4.md) — Clinician switches organization with explicit new context.

## Implementation and test procedure

1. Identify the public interface or local module this task owns. Translate the deliverable into a typed contract, explicit state transitions or a bounded algorithm as appropriate. Write an independently specified fixture for the worked example before coding; preserve its inputs and expected result.
2. Implement the stated behavior: Provide tightly controlled break-glass reason, time limit, notification and review. Keep the public interface documented, error paths explicit, and code integrated into the actual product entry point or named test harness.
3. Run the positive scenario below; inspect durable output, state or observed behavior rather than merely checking a successful return. Run the failure scenario independently, verify prohibited side effects did not occur, and add regression coverage at the owning boundary.
4. Exercise the real integration prerequisites, run affected suites and compare the result to the reference journey. If this is a contract/proof task, publish the reviewed specification, fixtures, measured results and support limits; do not fabricate a production implementation.

## Worked example / independent oracle

**Input and expected result:** Authorized emergency access creates complete audit and expires.

**Boundary input and expected result:** Ordinary denied request cannot silently become emergency access.

Capture exact fixture data, commands, revision and expected versus observed result. Where the contract is not yet settled, record the decision in the decision register and update contract fixtures before downstream implementation. Fixtures must not merely echo output generated by the system under test.

## Acceptance criteria

- [ ] Authorized emergency access creates complete audit and expires.
- [ ] Ordinary denied request cannot silently become emergency access.
- [ ] Public contract, regression tests and error behavior are documented; actual integration prerequisites pass. Any unsupported capabilities remain visibly unsupported.
- [ ] The relevant [release criteria](../../Release-criteria.md) and threat/safety constraints are met or explicitly identified as unverified. Do not check completion based only on a mocked or unexecuted test.

## Related work and ownership

- [E27-T1 · Implement clinical relationship policy](../../E27-Clinical-access-confidentiality-and-patient-rights/E27-Task-1-Implement-clinical-relationship-policy/E27-Task-1.md)
- [E27-T4 · Implement emergency break-glass workflow](../../E27-Clinical-access-confidentiality-and-patient-rights/E27-Task-4-Implement-emergency-break-glass-workflow/E27-Task-4.md)
- [E27-T5 · Implement staff role and affiliation revocation](../../E27-Clinical-access-confidentiality-and-patient-rights/E27-Task-5-Implement-staff-role-and-affiliation-revocation/E27-Task-5.md)

Coordinate with the owners above if scope overlaps. Detailed engineering slices own their features; integration envelopes own compatibility and end-to-end evidence. A related-work link is not a hard dependency.

## Evidence and handoff

- Revision / review: _pending_
- Commands and fixture IDs: _pending_
- Positive and negative observed results: _pending_
- Integration evidence, unresolved limits, and changed contract versions: _pending_

### Direct dependants (start or completion)

- [E5-T1 · Implement append-only clinical version history](../../E5-Longitudinal-patient-record/E5-Task-1-Implement-append-only-clinical-version-history/E5-Task-1.md)
- [E7-T1 · Model consent and lawful access policy](../../E7-Consent-confidentiality-and-information-governance/E7-Task-1-Model-consent-and-lawful-access-policy/E7-Task-1.md)
- [E8-T1 · Implement encounter lifecycle](../../E8-Clinical-encounter-and-GP-workflow/E8-Task-1-Implement-encounter-lifecycle/E8-Task-1.md)
- [E17-T1 · Implement reliable clinical outbox and inbox](../../E17-Cross-organization-messaging-and-integration/E17-Task-1-Implement-reliable-clinical-outbox-and-inbox/E17-Task-1.md)
- [E20-T1 · Implement tamper-evident audit event stream](../../E20-Audit-and-security-monitoring/E20-Task-1-Implement-tamper-evident-audit-event-stream/E20-Task-1.md)
- [E39-T1 · Qualify full local district journey](../../E39-Production-readiness-and-approvals/E39-Task-1-Qualify-full-local-district-journey/E39-Task-1.md)
