# E4-T3 · Implement integration capability and version negotiation

[Plan](../../README.md) · [Tasks](../../Tasks.md) · [Contributor guide](../../Working-on-a-task.md) · [Architecture](../../Architecture.md) · [Decisions](../../Decisions.md) · [E4 · Interoperability and canonical clinical contracts](../E4.md)

**Phase:** Local implementation and qualification · **Ownership:** `packages/fhir,packages/contracts` · **Kind:** integration

- [ ] Complete and verified

## Deliverable and implementation boundary

Define source-specific interfaces, supported resources and conformance statements.

This is an integration envelope for the original plan. Reuse detailed task implementations; do not independently rebuild their interfaces or duplicate modules. Deliver the remaining original scope and the joined behavior. Read the actual checkout first. The [architecture contract](../../Architecture.md) and [decision register](../../Decisions.md) are normative for this plan; a proposed module path is not a mandate to create redundant code.

## Readiness to start

- [E1-T3 · Build reproducible synthetic workspace](../../E1-District-scope-and-clinical-safety-foundations/E1-Task-3-Build-reproducible-synthetic-workspace/E1-Task-3.md) — Clean CPU-only VM runs repeatable synthetic tests without Docker.
- [E24-T4 · Define organizational accountability and care ownership](../../E24-Clinical-governance-and-interoperability-architecture/E24-Task-4-Define-organizational-accountability-and-care-ownership/E24-Task-4.md) — Referral transfer retains sender responsibility until accepted by named recipient.
- [E24-T5 · Define source-of-truth and provenance contracts](../../E24-Clinical-governance-and-interoperability-architecture/E24-Task-5-Define-source-of-truth-and-provenance-contracts/E24-Task-5.md) — External corrected lab result remains traceable to original and source system.

A verified contract or explicitly reviewed fixture is sufficient to start producer/consumer work where the implementation is not yet integrated. Record the fixture version and assumptions in your handoff. The start links above are hard prerequisites; integration links below must be real before completion.

## Integration prerequisites

- [E4-T2 · Implement resource validation and terminology interfaces](../E4-Task-2-Implement-resource-validation-and-terminology-interfaces/E4-Task-2.md) — Valid clinical bundle is accepted and invalid code is identified by path.
- [E26-T1 · Define versioned resource mapping catalogue](../../E26-Interoperability-and-terminology-infrastructure/E26-Task-1-Define-versioned-resource-mapping-catalogue/E26-Task-1.md) — Reference synthetic payload maps roundtrip with identifiers and provenance.
- [E26-T2 · Implement FHIR resource validation pipeline](../../E26-Interoperability-and-terminology-infrastructure/E26-Task-2-Implement-FHIR-resource-validation-pipeline/E26-Task-2.md) — Valid profile fixture accepted and version recorded.
- [E26-T3 · Implement terminology service abstraction](../../E26-Interoperability-and-terminology-infrastructure/E26-Task-3-Implement-terminology-service-abstraction/E26-Task-3.md) — Synthetic coding fixture returns versioned display and membership.
- [E26-T4 · Implement code mapping and equivalence review](../../E26-Interoperability-and-terminology-infrastructure/E26-Task-4-Implement-code-mapping-and-equivalence-review/E26-Task-4.md) — Approved mapping preserves source code and target relationship.
- [E26-T5 · Implement FHIR search and pagination contract](../../E26-Interoperability-and-terminology-infrastructure/E26-Task-5-Implement-FHIR-search-and-pagination-contract/E26-Task-5.md) — Authorized query returns correct resource versions across pages.
- [E26-T6 · Implement conditional create/update and concurrency](../../E26-Interoperability-and-terminology-infrastructure/E26-Task-6-Implement-conditional-create-update-and-concurrency/E26-Task-6.md) — Repeated conditional create returns one resource; stale update conflicts.
- [E26-T7 · Implement HL7 v2 adapter boundary](../../E26-Interoperability-and-terminology-infrastructure/E26-Task-7-Implement-HL7-v2-adapter-boundary/E26-Task-7.md) — ADT/result fixture maps to correct encounter and observation with source preservation.
- [E26-T8 · Implement document exchange adapter](../../E26-Interoperability-and-terminology-infrastructure/E26-Task-8-Implement-document-exchange-adapter/E26-Task-8.md) — Synthetic discharge PDF links to correct encounter and source.
- [E26-T9 · Implement integration onboarding and conformance pack](../../E26-Interoperability-and-terminology-infrastructure/E26-Task-9-Implement-integration-onboarding-and-conformance-pack/E26-Task-9.md) — New simulator passes contract and sends acknowledged event.
- [E4-T4 · Implement profile version compatibility matrix](../E4-Task-4-Implement-profile-version-compatibility-matrix/E4-Task-4.md) — Compatible partner selects shared version.

## Implementation and test procedure

1. Identify the public interface or local module this task owns. Translate the deliverable into a typed contract, explicit state transitions or a bounded algorithm as appropriate. Write an independently specified fixture for the worked example before coding; preserve its inputs and expected result.
2. Implement the stated behavior: Define source-specific interfaces, supported resources and conformance statements. Keep the public interface documented, error paths explicit, and code integrated into the actual product entry point or named test harness.
3. Run the positive scenario below; inspect durable output, state or observed behavior rather than merely checking a successful return. Run the failure scenario independently, verify prohibited side effects did not occur, and add regression coverage at the owning boundary.
4. Exercise the real integration prerequisites, run affected suites and compare the result to the reference journey. If this is a contract/proof task, publish the reviewed specification, fixtures, measured results and support limits; do not fabricate a production implementation.

## Worked example / independent oracle

**Input and expected result:** Two synthetic systems exchange supported versioned resources.

**Boundary input and expected result:** Incompatible versions quarantine messages for review.

Capture exact fixture data, commands, revision and expected versus observed result. Where the contract is not yet settled, record the decision in the decision register and update contract fixtures before downstream implementation. Fixtures must not merely echo output generated by the system under test.

## Acceptance criteria

- [ ] Two synthetic systems exchange supported versioned resources.
- [ ] Incompatible versions quarantine messages for review.
- [ ] Public contract, regression tests and error behavior are documented; actual integration prerequisites pass. Any unsupported capabilities remain visibly unsupported.
- [ ] The relevant [release criteria](../../Release-criteria.md) and threat/safety constraints are met or explicitly identified as unverified. Do not check completion based only on a mocked or unexecuted test.

## Related work and ownership

- [E26-T1 · Define versioned resource mapping catalogue](../../E26-Interoperability-and-terminology-infrastructure/E26-Task-1-Define-versioned-resource-mapping-catalogue/E26-Task-1.md)
- [E26-T2 · Implement FHIR resource validation pipeline](../../E26-Interoperability-and-terminology-infrastructure/E26-Task-2-Implement-FHIR-resource-validation-pipeline/E26-Task-2.md)
- [E26-T3 · Implement terminology service abstraction](../../E26-Interoperability-and-terminology-infrastructure/E26-Task-3-Implement-terminology-service-abstraction/E26-Task-3.md)
- [E26-T4 · Implement code mapping and equivalence review](../../E26-Interoperability-and-terminology-infrastructure/E26-Task-4-Implement-code-mapping-and-equivalence-review/E26-Task-4.md)
- [E26-T5 · Implement FHIR search and pagination contract](../../E26-Interoperability-and-terminology-infrastructure/E26-Task-5-Implement-FHIR-search-and-pagination-contract/E26-Task-5.md)
- [E26-T6 · Implement conditional create/update and concurrency](../../E26-Interoperability-and-terminology-infrastructure/E26-Task-6-Implement-conditional-create-update-and-concurrency/E26-Task-6.md)
- [E26-T7 · Implement HL7 v2 adapter boundary](../../E26-Interoperability-and-terminology-infrastructure/E26-Task-7-Implement-HL7-v2-adapter-boundary/E26-Task-7.md)
- [E26-T8 · Implement document exchange adapter](../../E26-Interoperability-and-terminology-infrastructure/E26-Task-8-Implement-document-exchange-adapter/E26-Task-8.md)
- [E26-T9 · Implement integration onboarding and conformance pack](../../E26-Interoperability-and-terminology-infrastructure/E26-Task-9-Implement-integration-onboarding-and-conformance-pack/E26-Task-9.md)

Coordinate with the owners above if scope overlaps. Detailed engineering slices own their features; integration envelopes own compatibility and end-to-end evidence. A related-work link is not a hard dependency.

## Evidence and handoff

- Revision / review: _pending_
- Commands and fixture IDs: _pending_
- Positive and negative observed results: _pending_
- Integration evidence, unresolved limits, and changed contract versions: _pending_

### Direct dependants (start or completion)

- [E5-T1 · Implement append-only clinical version history](../../E5-Longitudinal-patient-record/E5-Task-1-Implement-append-only-clinical-version-history/E5-Task-1.md)
- [E17-T1 · Implement reliable clinical outbox and inbox](../../E17-Cross-organization-messaging-and-integration/E17-Task-1-Implement-reliable-clinical-outbox-and-inbox/E17-Task-1.md)
- [E39-T1 · Qualify full local district journey](../../E39-Production-readiness-and-approvals/E39-Task-1-Qualify-full-local-district-journey/E39-Task-1.md)
