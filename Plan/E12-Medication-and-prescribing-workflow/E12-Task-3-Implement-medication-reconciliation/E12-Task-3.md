# E12-T3 · Implement medication reconciliation

[Plan](../../README.md) · [Tasks](../../Tasks.md) · [Contributor guide](../../Working-on-a-task.md) · [Architecture](../../Architecture.md) · [Decisions](../../Decisions.md) · [E12 · Medication and prescribing workflow](../E12.md)

**Phase:** Local implementation and qualification · **Ownership:** `packages/medication` · **Kind:** integration

- [ ] Complete and verified

## Deliverable and implementation boundary

Compare source medication lists, record clinician decisions and resolved discrepancies with provenance.

This is an integration envelope for the original plan. Reuse detailed task implementations; do not independently rebuild their interfaces or duplicate modules. Deliver the remaining original scope and the joined behavior. Read the actual checkout first. The [architecture contract](../../Architecture.md) and [decision register](../../Decisions.md) are normative for this plan; a proposed module path is not a mandate to create redundant code.

## Readiness to start

- [E1-T3 · Build reproducible synthetic workspace](../../E1-District-scope-and-clinical-safety-foundations/E1-Task-3-Build-reproducible-synthetic-workspace/E1-Task-3.md) — Clean CPU-only VM runs repeatable synthetic tests without Docker.
- [E24-T4 · Define organizational accountability and care ownership](../../E24-Clinical-governance-and-interoperability-architecture/E24-Task-4-Define-organizational-accountability-and-care-ownership/E24-Task-4.md) — Referral transfer retains sender responsibility until accepted by named recipient.
- [E24-T5 · Define source-of-truth and provenance contracts](../../E24-Clinical-governance-and-interoperability-architecture/E24-Task-5-Define-source-of-truth-and-provenance-contracts/E24-Task-5.md) — External corrected lab result remains traceable to original and source system.

A verified contract or explicitly reviewed fixture is sufficient to start producer/consumer work where the implementation is not yet integrated. Record the fixture version and assumptions in your handoff. The start links above are hard prerequisites; integration links below must be real before completion.

## Integration prerequisites

- [E12-T2 · Implement prescription authoring and signing](../E12-Task-2-Implement-prescription-authoring-and-signing/E12-Task-2.md) — Clinician issues synthetic prescription linked to encounter.
- [E33-T1 · Implement medication product and substance reference](../../E33-Medication-and-prescribing-safety-depth/E33-Task-1-Implement-medication-product-and-substance-reference/E33-Task-1.md) — Same substance in two strengths remains distinct products.
- [E33-T2 · Implement exact dose and unit representation](../../E33-Medication-and-prescribing-safety-depth/E33-Task-2-Implement-exact-dose-and-unit-representation/E33-Task-2.md) — A microgram prescription retains exact unit, frequency and text.
- [E33-T3 · Implement medication order lifecycle](../../E33-Medication-and-prescribing-safety-depth/E33-Task-3-Implement-medication-order-lifecycle/E33-Task-3.md) — Clinician signs approved order and pharmacy receives versioned request.
- [E33-T4 · Implement prescription authorization and signature evidence](../../E33-Medication-and-prescribing-safety-depth/E33-Task-4-Implement-prescription-authorization-and-signature-evidence/E33-Task-4.md) — Signed synthetic order verifies unchanged payload and author.
- [E33-T5 · Implement deterministic allergy review controls](../../E33-Medication-and-prescribing-safety-depth/E33-Task-5-Implement-deterministic-allergy-review-controls/E33-Task-5.md) — Known exact allergy triggers reviewed blocking/warning behavior.
- [E33-T6 · Implement medication interaction data boundary](../../E33-Medication-and-prescribing-safety-depth/E33-Task-6-Implement-medication-interaction-data-boundary/E33-Task-6.md) — Synthetic approved reference pair produces expected alert and rationale.
- [E33-T7 · Implement dose and duplicate order validation](../../E33-Medication-and-prescribing-safety-depth/E33-Task-7-Implement-dose-and-duplicate-order-validation/E33-Task-7.md) — Duplicate synthetic order produces explicit review requirement.
- [E33-T8 · Implement medication reconciliation workflow](../../E33-Medication-and-prescribing-safety-depth/E33-Task-8-Implement-medication-reconciliation-workflow/E33-Task-8.md) — Reviewer resolves change at admission and discharge with provenance.
- [E33-T9 · Implement medication cessation and amendment](../../E33-Medication-and-prescribing-safety-depth/E33-Task-9-Implement-medication-cessation-and-amendment/E33-Task-9.md) — Stopped order blocks future administration per policy and notifies pharmacy.
- [E33-T10 · Implement controlled medication workflow boundaries](../../E33-Medication-and-prescribing-safety-depth/E33-Task-10-Implement-controlled-medication-workflow-boundaries/E33-Task-10.md) — Supported controlled workflow enforces reviewed additional checks.
- [E12-T4 · Implement prescription cancellation acknowledgement](../E12-Task-4-Implement-prescription-cancellation-acknowledgement/E12-Task-4.md) — Pharmacy confirms cancellation before further fill.

## Implementation and test procedure

1. Identify the public interface or local module this task owns. Translate the deliverable into a typed contract, explicit state transitions or a bounded algorithm as appropriate. Write an independently specified fixture for the worked example before coding; preserve its inputs and expected result.
2. Implement the stated behavior: Compare source medication lists, record clinician decisions and resolved discrepancies with provenance. Keep the public interface documented, error paths explicit, and code integrated into the actual product entry point or named test harness.
3. Run the positive scenario below; inspect durable output, state or observed behavior rather than merely checking a successful return. Run the failure scenario independently, verify prohibited side effects did not occur, and add regression coverage at the owning boundary.
4. Exercise the real integration prerequisites, run affected suites and compare the result to the reference journey. If this is a contract/proof task, publish the reviewed specification, fixtures, measured results and support limits; do not fabricate a production implementation.

## Worked example / independent oracle

**Input and expected result:** Discharge changes are reconciled and GP receives updated list.

**Boundary input and expected result:** Conflicting doses remain prominently unresolved until reviewed.

Capture exact fixture data, commands, revision and expected versus observed result. Where the contract is not yet settled, record the decision in the decision register and update contract fixtures before downstream implementation. Fixtures must not merely echo output generated by the system under test.

## Acceptance criteria

- [ ] Discharge changes are reconciled and GP receives updated list.
- [ ] Conflicting doses remain prominently unresolved until reviewed.
- [ ] Public contract, regression tests and error behavior are documented; actual integration prerequisites pass. Any unsupported capabilities remain visibly unsupported.
- [ ] The relevant [release criteria](../../Release-criteria.md) and threat/safety constraints are met or explicitly identified as unverified. Do not check completion based only on a mocked or unexecuted test.

## Related work and ownership

- [E33-T1 · Implement medication product and substance reference](../../E33-Medication-and-prescribing-safety-depth/E33-Task-1-Implement-medication-product-and-substance-reference/E33-Task-1.md)
- [E33-T2 · Implement exact dose and unit representation](../../E33-Medication-and-prescribing-safety-depth/E33-Task-2-Implement-exact-dose-and-unit-representation/E33-Task-2.md)
- [E33-T3 · Implement medication order lifecycle](../../E33-Medication-and-prescribing-safety-depth/E33-Task-3-Implement-medication-order-lifecycle/E33-Task-3.md)
- [E33-T4 · Implement prescription authorization and signature evidence](../../E33-Medication-and-prescribing-safety-depth/E33-Task-4-Implement-prescription-authorization-and-signature-evidence/E33-Task-4.md)
- [E33-T5 · Implement deterministic allergy review controls](../../E33-Medication-and-prescribing-safety-depth/E33-Task-5-Implement-deterministic-allergy-review-controls/E33-Task-5.md)
- [E33-T6 · Implement medication interaction data boundary](../../E33-Medication-and-prescribing-safety-depth/E33-Task-6-Implement-medication-interaction-data-boundary/E33-Task-6.md)
- [E33-T7 · Implement dose and duplicate order validation](../../E33-Medication-and-prescribing-safety-depth/E33-Task-7-Implement-dose-and-duplicate-order-validation/E33-Task-7.md)
- [E33-T8 · Implement medication reconciliation workflow](../../E33-Medication-and-prescribing-safety-depth/E33-Task-8-Implement-medication-reconciliation-workflow/E33-Task-8.md)
- [E33-T9 · Implement medication cessation and amendment](../../E33-Medication-and-prescribing-safety-depth/E33-Task-9-Implement-medication-cessation-and-amendment/E33-Task-9.md)
- [E33-T10 · Implement controlled medication workflow boundaries](../../E33-Medication-and-prescribing-safety-depth/E33-Task-10-Implement-controlled-medication-workflow-boundaries/E33-Task-10.md)

Coordinate with the owners above if scope overlaps. Detailed engineering slices own their features; integration envelopes own compatibility and end-to-end evidence. A related-work link is not a hard dependency.

## Evidence and handoff

- Revision / review: _pending_
- Commands and fixture IDs: _pending_
- Positive and negative observed results: _pending_
- Integration evidence, unresolved limits, and changed contract versions: _pending_

### Direct dependants (start or completion)

- [E13-T1 · Implement pharmacy prescription receipt](../../E13-Pharmacy-and-dispensing/E13-Task-1-Implement-pharmacy-prescription-receipt/E13-Task-1.md)
- [E16-T1 · Implement accessible patient timeline](../../E16-Patient-portal-and-proxy-access/E16-Task-1-Implement-accessible-patient-timeline/E16-Task-1.md)
- [E22-T1 · Build independent clinical journey truth set](../../E22-Clinical-verification-and-hazard-testing/E22-Task-1-Build-independent-clinical-journey-truth-set/E22-Task-1.md)
- [E39-T1 · Qualify full local district journey](../../E39-Production-readiness-and-approvals/E39-Task-1-Qualify-full-local-district-journey/E39-Task-1.md)
