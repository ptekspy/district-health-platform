# E18-T1 · Implement secure role-scoped notification routing

[Plan](../../README.md) · [Tasks](../../Tasks.md) · [Contributor guide](../../Working-on-a-task.md) · [Architecture](../../Architecture.md) · [Decisions](../../Decisions.md) · [E18 · Operational communications and notifications](../E18.md)

**Phase:** Local implementation and qualification · **Ownership:** `packages/notifications` · **Kind:** integration

- [ ] Complete and verified

## Deliverable and implementation boundary

Use event outbox, purpose and recipient validation with minimal content.

This is an integration envelope for the original plan. Reuse detailed task implementations; do not independently rebuild their interfaces or duplicate modules. Deliver the remaining original scope and the joined behavior. Read the actual checkout first. The [architecture contract](../../Architecture.md) and [decision register](../../Decisions.md) are normative for this plan; a proposed module path is not a mandate to create redundant code.

## Readiness to start

- [E1-T3 · Build reproducible synthetic workspace](../../E1-District-scope-and-clinical-safety-foundations/E1-Task-3-Build-reproducible-synthetic-workspace/E1-Task-3.md) — Clean CPU-only VM runs repeatable synthetic tests without Docker.
- [E24-T4 · Define organizational accountability and care ownership](../../E24-Clinical-governance-and-interoperability-architecture/E24-Task-4-Define-organizational-accountability-and-care-ownership/E24-Task-4.md) — Referral transfer retains sender responsibility until accepted by named recipient.
- [E24-T5 · Define source-of-truth and provenance contracts](../../E24-Clinical-governance-and-interoperability-architecture/E24-Task-5-Define-source-of-truth-and-provenance-contracts/E24-Task-5.md) — External corrected lab result remains traceable to original and source system.

A verified contract or explicitly reviewed fixture is sufficient to start producer/consumer work where the implementation is not yet integrated. Record the fixture version and assumptions in your handoff. The start links above are hard prerequisites; integration links below must be real before completion.

## Integration prerequisites

- [E7-T3 · Implement subject access and retention workflow](../../E7-Consent-confidentiality-and-information-governance/E7-Task-3-Implement-subject-access-and-retention-workflow/E7-Task-3.md) — Synthetic patient receives authorized record with audit and exclusions explained.
- [E9-T3 · Implement cross-organization care tasks](../../E9-Referrals-and-care-coordination/E9-Task-3-Implement-cross-organization-care-tasks/E9-Task-3.md) — Discharge follow-up reaches correct GP team and is acknowledged.
- [E13-T3 · Implement medication stock and reconciliation](../../E13-Pharmacy-and-dispensing/E13-Task-3-Implement-medication-stock-and-reconciliation/E13-Task-3.md) — Dispense reduces correct stock and audit links to prescription.
- [E14-T3 · Implement acknowledgement and result follow-up](../../E14-Laboratory-and-diagnostic-results/E14-Task-3-Implement-acknowledgement-and-result-follow-up/E14-Task-3.md) — Result is acknowledged and linked follow-up completed.
- [E17-T3 · Implement authorized interface onboarding workflow](../../E17-Cross-organization-messaging-and-integration/E17-Task-3-Implement-authorized-interface-onboarding-workflow/E17-Task-3.md) — Reviewed checklist identifies actual evidence for each supported integration.

## Implementation and test procedure

1. Identify the public interface or local module this task owns. Translate the deliverable into a typed contract, explicit state transitions or a bounded algorithm as appropriate. Write an independently specified fixture for the worked example before coding; preserve its inputs and expected result.
2. Implement the stated behavior: Use event outbox, purpose and recipient validation with minimal content. Keep the public interface documented, error paths explicit, and code integrated into the actual product entry point or named test harness.
3. Run the positive scenario below; inspect durable output, state or observed behavior rather than merely checking a successful return. Run the failure scenario independently, verify prohibited side effects did not occur, and add regression coverage at the owning boundary.
4. Exercise the real integration prerequisites, run affected suites and compare the result to the reference journey. If this is a contract/proof task, publish the reviewed specification, fixtures, measured results and support limits; do not fabricate a production implementation.

## Worked example / independent oracle

**Input and expected result:** Care task notifies assigned clinician and patient gets approved reminder.

**Boundary input and expected result:** Unauthorized recipient cannot infer clinical content.

Capture exact fixture data, commands, revision and expected versus observed result. Where the contract is not yet settled, record the decision in the decision register and update contract fixtures before downstream implementation. Fixtures must not merely echo output generated by the system under test.

## Acceptance criteria

- [ ] Care task notifies assigned clinician and patient gets approved reminder.
- [ ] Unauthorized recipient cannot infer clinical content.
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

- [E18-T2 · Implement escalation and acknowledgement policies](../E18-Task-2-Implement-escalation-and-acknowledgement-policies/E18-Task-2.md)
- [E18-T4 · Implement clinical message escalation routing](../E18-Task-4-Implement-clinical-message-escalation-routing/E18-Task-4.md)
- [E39-T1 · Qualify full local district journey](../../E39-Production-readiness-and-approvals/E39-Task-1-Qualify-full-local-district-journey/E39-Task-1.md)
