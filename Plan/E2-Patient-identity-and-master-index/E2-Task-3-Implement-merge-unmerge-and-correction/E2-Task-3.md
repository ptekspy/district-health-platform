# E2-T3 · Implement merge unmerge and correction

[Plan](../../README.md) · [Tasks](../../Tasks.md) · [Contributor guide](../../Working-on-a-task.md) · [Architecture](../../Architecture.md) · [Decisions](../../Decisions.md) · [E2 · Patient identity and master index](../E2.md)

**Phase:** Local implementation and qualification · **Ownership:** `packages/identity` · **Kind:** integration

- [ ] Complete and verified

## Deliverable and implementation boundary

Require authorized review, preserve source IDs, references and event history; support reversible correction.

This is an integration envelope for the original plan. Reuse detailed task implementations; do not independently rebuild their interfaces or duplicate modules. Deliver the remaining original scope and the joined behavior. Read the actual checkout first. The [architecture contract](../../Architecture.md) and [decision register](../../Decisions.md) are normative for this plan; a proposed module path is not a mandate to create redundant code.

## Readiness to start

- [E1-T3 · Build reproducible synthetic workspace](../../E1-District-scope-and-clinical-safety-foundations/E1-Task-3-Build-reproducible-synthetic-workspace/E1-Task-3.md) — Clean CPU-only VM runs repeatable synthetic tests without Docker.
- [E24-T4 · Define organizational accountability and care ownership](../../E24-Clinical-governance-and-interoperability-architecture/E24-Task-4-Define-organizational-accountability-and-care-ownership/E24-Task-4.md) — Referral transfer retains sender responsibility until accepted by named recipient.
- [E24-T5 · Define source-of-truth and provenance contracts](../../E24-Clinical-governance-and-interoperability-architecture/E24-Task-5-Define-source-of-truth-and-provenance-contracts/E24-Task-5.md) — External corrected lab result remains traceable to original and source system.

A verified contract or explicitly reviewed fixture is sufficient to start producer/consumer work where the implementation is not yet integrated. Record the fixture version and assumptions in your handoff. The start links above are hard prerequisites; integration links below must be real before completion.

## Integration prerequisites

- [E2-T2 · Implement deterministic patient matching and review](../E2-Task-2-Implement-deterministic-patient-matching-and-review/E2-Task-2.md) — Known duplicate fixture produces an explainable review candidate.
- [E25-T1 · Implement identity identifier validation](../../E25-Master-patient-index-and-identity-safety/E25-Task-1-Implement-identity-identifier-validation/E25-Task-1.md) — Same value in distinct systems is not considered same identifier.
- [E25-T2 · Implement demographic normalization](../../E25-Master-patient-index-and-identity-safety/E25-Task-2-Implement-demographic-normalization/E25-Task-2.md) — Hyphenated name and historical address remain searchable with provenance.
- [E25-T3 · Implement exact matching and candidate search](../../E25-Master-patient-index-and-identity-safety/E25-Task-3-Implement-exact-matching-and-candidate-search/E25-Task-3.md) — Verified identifier match points to correct patient despite changed address.
- [E25-T4 · Implement manual identity adjudication queue](../../E25-Master-patient-index-and-identity-safety/E25-Task-4-Implement-manual-identity-adjudication-queue/E25-Task-4.md) — Reviewer resolves synthetic duplicate with explicit reason and audit.
- [E25-T5 · Implement reversible merge and unmerge](../../E25-Master-patient-index-and-identity-safety/E25-Task-5-Implement-reversible-merge-and-unmerge/E25-Task-5.md) — Merge duplicate then unmerge restores original resource associations.
- [E25-T6 · Implement wrong-patient action guard](../../E25-Master-patient-index-and-identity-safety/E25-Task-6-Implement-wrong-patient-action-guard/E25-Task-6.md) — Clinician changing tabs cannot sign a prescription for prior patient by accident.
- [E25-T7 · Implement patient identity correction propagation](../../E25-Master-patient-index-and-identity-safety/E25-Task-7-Implement-patient-identity-correction-propagation/E25-Task-7.md) — Name correction updates current header and retains prior authored name.
- [E25-T8 · Implement patient search confidentiality](../../E25-Master-patient-index-and-identity-safety/E25-Task-8-Implement-patient-search-confidentiality/E25-Task-8.md) — Authorized care team sees matching patient under explicit policy.
- [E2-T4 · Implement source identifier conflict queue](../E2-Task-4-Implement-source-identifier-conflict-queue/E2-Task-4.md) — Two providers with conflicting identifier evidence remain separate pending review.

## Implementation and test procedure

1. Identify the public interface or local module this task owns. Translate the deliverable into a typed contract, explicit state transitions or a bounded algorithm as appropriate. Write an independently specified fixture for the worked example before coding; preserve its inputs and expected result.
2. Implement the stated behavior: Require authorized review, preserve source IDs, references and event history; support reversible correction. Keep the public interface documented, error paths explicit, and code integrated into the actual product entry point or named test harness.
3. Run the positive scenario below; inspect durable output, state or observed behavior rather than merely checking a successful return. Run the failure scenario independently, verify prohibited side effects did not occur, and add regression coverage at the owning boundary.
4. Exercise the real integration prerequisites, run affected suites and compare the result to the reference journey. If this is a contract/proof task, publish the reviewed specification, fixtures, measured results and support limits; do not fabricate a production implementation.

## Worked example / independent oracle

**Input and expected result:** Approved duplicate merge preserves both clinical histories and can unmerge.

**Boundary input and expected result:** A mistaken merge never permanently loses original provenance.

Capture exact fixture data, commands, revision and expected versus observed result. Where the contract is not yet settled, record the decision in the decision register and update contract fixtures before downstream implementation. Fixtures must not merely echo output generated by the system under test.

## Acceptance criteria

- [ ] Approved duplicate merge preserves both clinical histories and can unmerge.
- [ ] A mistaken merge never permanently loses original provenance.
- [ ] Public contract, regression tests and error behavior are documented; actual integration prerequisites pass. Any unsupported capabilities remain visibly unsupported.
- [ ] The relevant [release criteria](../../Release-criteria.md) and threat/safety constraints are met or explicitly identified as unverified. Do not check completion based only on a mocked or unexecuted test.

## Related work and ownership

- [E25-T1 · Implement identity identifier validation](../../E25-Master-patient-index-and-identity-safety/E25-Task-1-Implement-identity-identifier-validation/E25-Task-1.md)
- [E25-T2 · Implement demographic normalization](../../E25-Master-patient-index-and-identity-safety/E25-Task-2-Implement-demographic-normalization/E25-Task-2.md)
- [E25-T3 · Implement exact matching and candidate search](../../E25-Master-patient-index-and-identity-safety/E25-Task-3-Implement-exact-matching-and-candidate-search/E25-Task-3.md)
- [E25-T4 · Implement manual identity adjudication queue](../../E25-Master-patient-index-and-identity-safety/E25-Task-4-Implement-manual-identity-adjudication-queue/E25-Task-4.md)
- [E25-T5 · Implement reversible merge and unmerge](../../E25-Master-patient-index-and-identity-safety/E25-Task-5-Implement-reversible-merge-and-unmerge/E25-Task-5.md)
- [E25-T6 · Implement wrong-patient action guard](../../E25-Master-patient-index-and-identity-safety/E25-Task-6-Implement-wrong-patient-action-guard/E25-Task-6.md)
- [E25-T7 · Implement patient identity correction propagation](../../E25-Master-patient-index-and-identity-safety/E25-Task-7-Implement-patient-identity-correction-propagation/E25-Task-7.md)
- [E25-T8 · Implement patient search confidentiality](../../E25-Master-patient-index-and-identity-safety/E25-Task-8-Implement-patient-search-confidentiality/E25-Task-8.md)

Coordinate with the owners above if scope overlaps. Detailed engineering slices own their features; integration envelopes own compatibility and end-to-end evidence. A related-work link is not a hard dependency.

## Evidence and handoff

- Revision / review: _pending_
- Commands and fixture IDs: _pending_
- Positive and negative observed results: _pending_
- Integration evidence, unresolved limits, and changed contract versions: _pending_

### Direct dependants (start or completion)

- [E4-T1 · Define canonical clinical resource mappings](../../E4-Interoperability-and-canonical-clinical-contracts/E4-Task-1-Define-canonical-clinical-resource-mappings/E4-Task-1.md)
- [E5-T1 · Implement append-only clinical version history](../../E5-Longitudinal-patient-record/E5-Task-1-Implement-append-only-clinical-version-history/E5-Task-1.md)
- [E39-T1 · Qualify full local district journey](../../E39-Production-readiness-and-approvals/E39-Task-1-Qualify-full-local-district-journey/E39-Task-1.md)
