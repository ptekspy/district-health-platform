# E13-T3 · Implement medication stock and reconciliation

[Plan](../../README.md) · [Tasks](../../Tasks.md) · [Contributor guide](../../Working-on-a-task.md) · [Architecture](../../Architecture.md) · [Decisions](../../Decisions.md) · [E13 · Pharmacy and dispensing](../E13.md)

**Phase:** Local implementation and qualification · **Ownership:** `packages/pharmacy,apps/pharmacy` · **Kind:** integration

- [ ] Complete and verified

## Deliverable and implementation boundary

Track inventory batches, expiry, stock movements and controlled adjustments in synthetic workflow.

This is an integration envelope for the original plan. Reuse detailed task implementations; do not independently rebuild their interfaces or duplicate modules. Deliver the remaining original scope and the joined behavior. Read the actual checkout first. The [architecture contract](../../Architecture.md) and [decision register](../../Decisions.md) are normative for this plan; a proposed module path is not a mandate to create redundant code.

## Readiness to start

- [E1-T3 · Build reproducible synthetic workspace](../../E1-District-scope-and-clinical-safety-foundations/E1-Task-3-Build-reproducible-synthetic-workspace/E1-Task-3.md) — Clean CPU-only VM runs repeatable synthetic tests without Docker.
- [E24-T4 · Define organizational accountability and care ownership](../../E24-Clinical-governance-and-interoperability-architecture/E24-Task-4-Define-organizational-accountability-and-care-ownership/E24-Task-4.md) — Referral transfer retains sender responsibility until accepted by named recipient.
- [E24-T5 · Define source-of-truth and provenance contracts](../../E24-Clinical-governance-and-interoperability-architecture/E24-Task-5-Define-source-of-truth-and-provenance-contracts/E24-Task-5.md) — External corrected lab result remains traceable to original and source system.

A verified contract or explicitly reviewed fixture is sufficient to start producer/consumer work where the implementation is not yet integrated. Record the fixture version and assumptions in your handoff. The start links above are hard prerequisites; integration links below must be real before completion.

## Integration prerequisites

- [E13-T2 · Implement dispensing and partial fulfillment](../E13-Task-2-Implement-dispensing-and-partial-fulfillment/E13-Task-2.md) — Partial fill updates outstanding amount and district record exactly once.
- [E34-T1 · Implement prescription inbox validation](../../E34-Pharmacy-and-dispensing-native-workflows/E34-Task-1-Implement-prescription-inbox-validation/E34-Task-1.md) — Same transmitted prescription appears once with correct status.
- [E34-T2 · Implement pharmacist clinical check and query](../../E34-Pharmacy-and-dispensing-native-workflows/E34-Task-2-Implement-pharmacist-clinical-check-and-query/E34-Task-2.md) — Pharmacist requests clarification and receives signed amended order.
- [E34-T3 · Implement dispensing quantity and partial fill](../../E34-Pharmacy-and-dispensing-native-workflows/E34-Task-3-Implement-dispensing-quantity-and-partial-fill/E34-Task-3.md) — Two partial fills sum exactly to authorized amount.
- [E34-T4 · Implement substitution and equivalent product review](../../E34-Pharmacy-and-dispensing-native-workflows/E34-Task-4-Implement-substitution-and-equivalent-product-review/E34-Task-4.md) — Approved substitution retains original request and rationale.
- [E34-T5 · Implement stock batches and expiry](../../E34-Pharmacy-and-dispensing-native-workflows/E34-Task-5-Implement-stock-batches-and-expiry/E34-Task-5.md) — Dispense consumes selected nonexpired batch and records movement.
- [E34-T6 · Implement dispensing label and patient verification](../../E34-Pharmacy-and-dispensing-native-workflows/E34-Task-6-Implement-dispensing-label-and-patient-verification/E34-Task-6.md) — Label uses exact authorized instructions and batch trace.
- [E34-T7 · Implement medication collection and delivery status](../../E34-Pharmacy-and-dispensing-native-workflows/E34-Task-7-Implement-medication-collection-and-delivery-status/E34-Task-7.md) — Patient collects verified item and GP can see dispense event.
- [E34-T8 · Implement recall and returns workflow](../../E34-Pharmacy-and-dispensing-native-workflows/E34-Task-8-Implement-recall-and-returns-workflow/E34-Task-8.md) — Synthetic recalled lot traces relevant dispenses without broad disclosure.
- [E13-T4 · Implement dispense reconciliation and stock adjustment audit](../E13-Task-4-Implement-dispense-reconciliation-and-stock-adjustment-audit/E13-Task-4.md) — Physical count discrepancy creates reviewed correction.

## Implementation and test procedure

1. Identify the public interface or local module this task owns. Translate the deliverable into a typed contract, explicit state transitions or a bounded algorithm as appropriate. Write an independently specified fixture for the worked example before coding; preserve its inputs and expected result.
2. Implement the stated behavior: Track inventory batches, expiry, stock movements and controlled adjustments in synthetic workflow. Keep the public interface documented, error paths explicit, and code integrated into the actual product entry point or named test harness.
3. Run the positive scenario below; inspect durable output, state or observed behavior rather than merely checking a successful return. Run the failure scenario independently, verify prohibited side effects did not occur, and add regression coverage at the owning boundary.
4. Exercise the real integration prerequisites, run affected suites and compare the result to the reference journey. If this is a contract/proof task, publish the reviewed specification, fixtures, measured results and support limits; do not fabricate a production implementation.

## Worked example / independent oracle

**Input and expected result:** Dispense reduces correct stock and audit links to prescription.

**Boundary input and expected result:** Expired stock and negative balances are rejected or escalated.

Capture exact fixture data, commands, revision and expected versus observed result. Where the contract is not yet settled, record the decision in the decision register and update contract fixtures before downstream implementation. Fixtures must not merely echo output generated by the system under test.

## Acceptance criteria

- [ ] Dispense reduces correct stock and audit links to prescription.
- [ ] Expired stock and negative balances are rejected or escalated.
- [ ] Public contract, regression tests and error behavior are documented; actual integration prerequisites pass. Any unsupported capabilities remain visibly unsupported.
- [ ] The relevant [release criteria](../../Release-criteria.md) and threat/safety constraints are met or explicitly identified as unverified. Do not check completion based only on a mocked or unexecuted test.

## Related work and ownership

- [E34-T1 · Implement prescription inbox validation](../../E34-Pharmacy-and-dispensing-native-workflows/E34-Task-1-Implement-prescription-inbox-validation/E34-Task-1.md)
- [E34-T2 · Implement pharmacist clinical check and query](../../E34-Pharmacy-and-dispensing-native-workflows/E34-Task-2-Implement-pharmacist-clinical-check-and-query/E34-Task-2.md)
- [E34-T3 · Implement dispensing quantity and partial fill](../../E34-Pharmacy-and-dispensing-native-workflows/E34-Task-3-Implement-dispensing-quantity-and-partial-fill/E34-Task-3.md)
- [E34-T4 · Implement substitution and equivalent product review](../../E34-Pharmacy-and-dispensing-native-workflows/E34-Task-4-Implement-substitution-and-equivalent-product-review/E34-Task-4.md)
- [E34-T5 · Implement stock batches and expiry](../../E34-Pharmacy-and-dispensing-native-workflows/E34-Task-5-Implement-stock-batches-and-expiry/E34-Task-5.md)
- [E34-T6 · Implement dispensing label and patient verification](../../E34-Pharmacy-and-dispensing-native-workflows/E34-Task-6-Implement-dispensing-label-and-patient-verification/E34-Task-6.md)
- [E34-T7 · Implement medication collection and delivery status](../../E34-Pharmacy-and-dispensing-native-workflows/E34-Task-7-Implement-medication-collection-and-delivery-status/E34-Task-7.md)
- [E34-T8 · Implement recall and returns workflow](../../E34-Pharmacy-and-dispensing-native-workflows/E34-Task-8-Implement-recall-and-returns-workflow/E34-Task-8.md)

Coordinate with the owners above if scope overlaps. Detailed engineering slices own their features; integration envelopes own compatibility and end-to-end evidence. A related-work link is not a hard dependency.

## Evidence and handoff

- Revision / review: _pending_
- Commands and fixture IDs: _pending_
- Positive and negative observed results: _pending_
- Integration evidence, unresolved limits, and changed contract versions: _pending_

### Direct dependants (start or completion)

- [E18-T1 · Implement secure role-scoped notification routing](../../E18-Operational-communications-and-notifications/E18-Task-1-Implement-secure-role-scoped-notification-routing/E18-Task-1.md)
- [E22-T1 · Build independent clinical journey truth set](../../E22-Clinical-verification-and-hazard-testing/E22-Task-1-Build-independent-clinical-journey-truth-set/E22-Task-1.md)
- [E39-T1 · Qualify full local district journey](../../E39-Production-readiness-and-approvals/E39-Task-1-Qualify-full-local-district-journey/E39-Task-1.md)
