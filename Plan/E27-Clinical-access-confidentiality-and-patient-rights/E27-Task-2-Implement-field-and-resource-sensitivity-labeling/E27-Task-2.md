# E27-T2 · Implement field and resource sensitivity labeling

[Plan](../../README.md) · [Tasks](../../Tasks.md) · [Contributor guide](../../Working-on-a-task.md) · [Architecture](../../Architecture.md) · [Decisions](../../Decisions.md) · [E27 · Clinical access confidentiality and patient rights](../E27.md)

**Phase:** Local implementation and qualification · **Ownership:** `packages/access,packages/audit,apps/governance` · **Kind:** engineering slice

- [ ] Complete and verified

## Deliverable and implementation boundary

Label restricted notes, safeguarding, sexual health and other reviewed categories; enforce filtering and safe summaries.

This is a separately owned engineering slice. Keep the change bounded to the stated contract; use versioned fixtures for parallel producer/consumer work. Read the actual checkout first. The [architecture contract](../../Architecture.md) and [decision register](../../Decisions.md) are normative for this plan; a proposed module path is not a mandate to create redundant code.

## Readiness to start

- [E27-T1 · Implement clinical relationship policy](../E27-Task-1-Implement-clinical-relationship-policy/E27-Task-1.md) — Clinician with active assignment can read necessary patient record.
- [E1-T3 · Build reproducible synthetic workspace](../../E1-District-scope-and-clinical-safety-foundations/E1-Task-3-Build-reproducible-synthetic-workspace/E1-Task-3.md) — Clean CPU-only VM runs repeatable synthetic tests without Docker.
- [E24-T4 · Define organizational accountability and care ownership](../../E24-Clinical-governance-and-interoperability-architecture/E24-Task-4-Define-organizational-accountability-and-care-ownership/E24-Task-4.md) — Referral transfer retains sender responsibility until accepted by named recipient.
- [E24-T5 · Define source-of-truth and provenance contracts](../../E24-Clinical-governance-and-interoperability-architecture/E24-Task-5-Define-source-of-truth-and-provenance-contracts/E24-Task-5.md) — External corrected lab result remains traceable to original and source system.

A verified contract or explicitly reviewed fixture is sufficient to start producer/consumer work where the implementation is not yet integrated. Record the fixture version and assumptions in your handoff. The start links above are hard prerequisites; integration links below must be real before completion.

## Integration prerequisites

- [E3-T1 · Model district organizations and sites](../../E3-Organizations-locations-and-staff-directory/E3-Task-1-Model-district-organizations-and-sites/E3-Task-1.md) — Directory resolves service and responsible organization for each referral.
- [E6-T1 · Implement identity and session boundaries](../../E6-Authentication-and-clinical-access/E6-Task-1-Implement-identity-and-session-boundaries/E6-Task-1.md) — Clinician and patient sessions see only intended surfaces.
- [E24-T2 · Create clinical safety lifecycle and hazard register](../../E24-Clinical-governance-and-interoperability-architecture/E24-Task-2-Create-clinical-safety-lifecycle-and-hazard-register/E24-Task-2.md) — Wrong-patient hazard links identity, UX and verification controls from day one.
- [E24-T3 · Define jurisdiction and standards register](../../E24-Clinical-governance-and-interoperability-architecture/E24-Task-3-Define-jurisdiction-and-standards-register/E24-Task-3.md) — Each obligation has applicability, evidence and review owner.
- [E24-T6 · Define district-wide trust and privacy architecture](../../E24-Clinical-governance-and-interoperability-architecture/E24-Task-6-Define-district-wide-trust-and-privacy-architecture/E24-Task-6.md) — Every access path maps to policy and audit event.
- [E24-T7 · Define clinical usability and human factors baseline](../../E24-Clinical-governance-and-interoperability-architecture/E24-Task-7-Define-clinical-usability-and-human-factors-baseline/E24-Task-7.md) — Two same-name patients can be distinguished before any clinical action.

## Implementation and test procedure

1. Identify the public interface or local module this task owns. Translate the deliverable into a typed contract, explicit state transitions or a bounded algorithm as appropriate. Write an independently specified fixture for the worked example before coding; preserve its inputs and expected result.
2. Implement the stated behavior: Label restricted notes, safeguarding, sexual health and other reviewed categories; enforce filtering and safe summaries. Keep the public interface documented, error paths explicit, and code integrated into the actual product entry point or named test harness.
3. Run the positive scenario below; inspect durable output, state or observed behavior rather than merely checking a successful return. Run the failure scenario independently, verify prohibited side effects did not occur, and add regression coverage at the owning boundary.
4. Exercise the real integration prerequisites, run affected suites and compare the result to the reference journey. If this is a contract/proof task, publish the reviewed specification, fixtures, measured results and support limits; do not fabricate a production implementation.

## Worked example / independent oracle

**Input and expected result:** Authorized specialist sees permitted sensitive content; ordinary viewer sees permitted subset.

**Boundary input and expected result:** Restricted record existence not leaked through metadata unless policy permits.

Capture exact fixture data, commands, revision and expected versus observed result. Where the contract is not yet settled, record the decision in the decision register and update contract fixtures before downstream implementation. Fixtures must not merely echo output generated by the system under test.

## Acceptance criteria

- [ ] Authorized specialist sees permitted sensitive content; ordinary viewer sees permitted subset.
- [ ] Restricted record existence not leaked through metadata unless policy permits.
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

- [E7-T3 · Implement subject access and retention workflow](../../E7-Consent-confidentiality-and-information-governance/E7-Task-3-Implement-subject-access-and-retention-workflow/E7-Task-3.md)
- [E27-T3 · Implement consent and lawful basis policy versioning](../E27-Task-3-Implement-consent-and-lawful-basis-policy-versioning/E27-Task-3.md)
- [E27-T4 · Implement emergency break-glass workflow](../E27-Task-4-Implement-emergency-break-glass-workflow/E27-Task-4.md)
- [E27-T6 · Implement proxy and delegated access semantics](../E27-Task-6-Implement-proxy-and-delegated-access-semantics/E27-Task-6.md)
- [E27-T7 · Implement subject access and disclosure review](../E27-Task-7-Implement-subject-access-and-disclosure-review/E27-Task-7.md)
- [E27-T8 · Implement retention legal hold and correction](../E27-Task-8-Implement-retention-legal-hold-and-correction/E27-Task-8.md)
- [E39-T1 · Qualify full local district journey](../../E39-Production-readiness-and-approvals/E39-Task-1-Qualify-full-local-district-journey/E39-Task-1.md)
