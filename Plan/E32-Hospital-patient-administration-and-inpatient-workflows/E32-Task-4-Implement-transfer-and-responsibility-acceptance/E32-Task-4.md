# E32-T4 · Implement transfer and responsibility acceptance

[Plan](../../README.md) · [Tasks](../../Tasks.md) · [Contributor guide](../../Working-on-a-task.md) · [Architecture](../../Architecture.md) · [Decisions](../../Decisions.md) · [E32 · Hospital patient administration and inpatient workflows](../E32.md)

**Phase:** Local implementation and qualification · **Ownership:** `apps/hospital,packages/inpatient` · **Kind:** engineering slice

- [ ] Complete and verified

## Deliverable and implementation boundary

Record origin, destination, handover, clinical team and acknowledgement; preserve care owner until accepted.

This is a separately owned engineering slice. Keep the change bounded to the stated contract; use versioned fixtures for parallel producer/consumer work. Read the actual checkout first. The [architecture contract](../../Architecture.md) and [decision register](../../Decisions.md) are normative for this plan; a proposed module path is not a mandate to create redundant code.

## Readiness to start

- [E32-T2 · Implement admission and encounter hierarchy](../E32-Task-2-Implement-admission-and-encounter-hierarchy/E32-Task-2.md) — ED visit transitions to inpatient stay with provenance.
- [E32-T3 · Implement bed and ward assignment](../E32-Task-3-Implement-bed-and-ward-assignment/E32-Task-3.md) — Atomic ward transfer frees old bed and occupies new bed.
- [E1-T3 · Build reproducible synthetic workspace](../../E1-District-scope-and-clinical-safety-foundations/E1-Task-3-Build-reproducible-synthetic-workspace/E1-Task-3.md) — Clean CPU-only VM runs repeatable synthetic tests without Docker.
- [E24-T4 · Define organizational accountability and care ownership](../../E24-Clinical-governance-and-interoperability-architecture/E24-Task-4-Define-organizational-accountability-and-care-ownership/E24-Task-4.md) — Referral transfer retains sender responsibility until accepted by named recipient.
- [E24-T5 · Define source-of-truth and provenance contracts](../../E24-Clinical-governance-and-interoperability-architecture/E24-Task-5-Define-source-of-truth-and-provenance-contracts/E24-Task-5.md) — External corrected lab result remains traceable to original and source system.

A verified contract or explicitly reviewed fixture is sufficient to start producer/consumer work where the implementation is not yet integrated. Record the fixture version and assumptions in your handoff. The start links above are hard prerequisites; integration links below must be real before completion.

## Integration prerequisites

- [E4-T1 · Define canonical clinical resource mappings](../../E4-Interoperability-and-canonical-clinical-contracts/E4-Task-1-Define-canonical-clinical-resource-mappings/E4-Task-1.md) — Synthetic resource corpus round-trips without losing required clinical context.
- [E2-T1 · Model patient identity and identifiers](../../E2-Patient-identity-and-master-index/E2-Task-1-Model-patient-identity-and-identifiers/E2-Task-1.md) — One synthetic person has multiple valid source identifiers linked correctly.
- [E24-T2 · Create clinical safety lifecycle and hazard register](../../E24-Clinical-governance-and-interoperability-architecture/E24-Task-2-Create-clinical-safety-lifecycle-and-hazard-register/E24-Task-2.md) — Wrong-patient hazard links identity, UX and verification controls from day one.
- [E24-T3 · Define jurisdiction and standards register](../../E24-Clinical-governance-and-interoperability-architecture/E24-Task-3-Define-jurisdiction-and-standards-register/E24-Task-3.md) — Each obligation has applicability, evidence and review owner.
- [E24-T6 · Define district-wide trust and privacy architecture](../../E24-Clinical-governance-and-interoperability-architecture/E24-Task-6-Define-district-wide-trust-and-privacy-architecture/E24-Task-6.md) — Every access path maps to policy and audit event.
- [E24-T7 · Define clinical usability and human factors baseline](../../E24-Clinical-governance-and-interoperability-architecture/E24-Task-7-Define-clinical-usability-and-human-factors-baseline/E24-Task-7.md) — Two same-name patients can be distinguished before any clinical action.

## Implementation and test procedure

1. Identify the public interface or local module this task owns. Translate the deliverable into a typed contract, explicit state transitions or a bounded algorithm as appropriate. Write an independently specified fixture for the worked example before coding; preserve its inputs and expected result.
2. Implement the stated behavior: Record origin, destination, handover, clinical team and acknowledgement; preserve care owner until accepted. Keep the public interface documented, error paths explicit, and code integrated into the actual product entry point or named test harness.
3. Run the positive scenario below; inspect durable output, state or observed behavior rather than merely checking a successful return. Run the failure scenario independently, verify prohibited side effects did not occur, and add regression coverage at the owning boundary.
4. Exercise the real integration prerequisites, run affected suites and compare the result to the reference journey. If this is a contract/proof task, publish the reviewed specification, fixtures, measured results and support limits; do not fabricate a production implementation.

## Worked example / independent oracle

**Input and expected result:** Ward B accepts patient and tasks transfer per explicit policy.

**Boundary input and expected result:** Transport movement alone does not imply clinician handoff.

Capture exact fixture data, commands, revision and expected versus observed result. Where the contract is not yet settled, record the decision in the decision register and update contract fixtures before downstream implementation. Fixtures must not merely echo output generated by the system under test.

## Acceptance criteria

- [ ] Ward B accepts patient and tasks transfer per explicit policy.
- [ ] Transport movement alone does not imply clinician handoff.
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

- [E11-T3 · Implement discharge planning](../../E11-Hospital-admissions-and-ward-operations/E11-Task-3-Implement-discharge-planning/E11-Task-3.md)
- [E32-T6 · Implement nursing task and shift handover](../E32-Task-6-Implement-nursing-task-and-shift-handover/E32-Task-6.md)
- [E32-T9 · Implement discharge planning and readiness checklist](../E32-Task-9-Implement-discharge-planning-and-readiness-checklist/E32-Task-9.md)
- [E39-T1 · Qualify full local district journey](../../E39-Production-readiness-and-approvals/E39-Task-1-Qualify-full-local-district-journey/E39-Task-1.md)
