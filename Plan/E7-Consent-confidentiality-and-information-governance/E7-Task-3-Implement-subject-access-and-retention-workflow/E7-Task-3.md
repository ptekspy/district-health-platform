# E7-T3 · Implement subject access and retention workflow

[Plan](../../README.md) · [Tasks](../../Tasks.md) · [Contributor guide](../../Working-on-a-task.md) · [Architecture](../../Architecture.md) · [Decisions](../../Decisions.md) · [E7 · Consent confidentiality and information governance](../E7.md)

**Phase:** Local implementation and qualification · **Ownership:** `packages/consent` · **Kind:** integration

- [ ] Complete and verified

## Deliverable and implementation boundary

Generate reviewed, redacted patient access packages; separate clinical retention and correction obligations.

This is an integration envelope for the original plan. Reuse detailed task implementations; do not independently rebuild their interfaces or duplicate modules. Deliver the remaining original scope and the joined behavior. Read the actual checkout first. The [architecture contract](../../Architecture.md) and [decision register](../../Decisions.md) are normative for this plan; a proposed module path is not a mandate to create redundant code.

## Readiness to start

- [E1-T3 · Build reproducible synthetic workspace](../../E1-District-scope-and-clinical-safety-foundations/E1-Task-3-Build-reproducible-synthetic-workspace/E1-Task-3.md) — Clean CPU-only VM runs repeatable synthetic tests without Docker.
- [E24-T4 · Define organizational accountability and care ownership](../../E24-Clinical-governance-and-interoperability-architecture/E24-Task-4-Define-organizational-accountability-and-care-ownership/E24-Task-4.md) — Referral transfer retains sender responsibility until accepted by named recipient.
- [E24-T5 · Define source-of-truth and provenance contracts](../../E24-Clinical-governance-and-interoperability-architecture/E24-Task-5-Define-source-of-truth-and-provenance-contracts/E24-Task-5.md) — External corrected lab result remains traceable to original and source system.

A verified contract or explicitly reviewed fixture is sufficient to start producer/consumer work where the implementation is not yet integrated. Record the fixture version and assumptions in your handoff. The start links above are hard prerequisites; integration links below must be real before completion.

## Integration prerequisites

- [E7-T2 · Implement confidentiality and sensitive record controls](../E7-Task-2-Implement-confidentiality-and-sensitive-record-controls/E7-Task-2.md) — Authorized care team sees required context while restricted fields remain protected.
- [E27-T2 · Implement field and resource sensitivity labeling](../../E27-Clinical-access-confidentiality-and-patient-rights/E27-Task-2-Implement-field-and-resource-sensitivity-labeling/E27-Task-2.md) — Authorized specialist sees permitted sensitive content; ordinary viewer sees permitted subset.
- [E27-T3 · Implement consent and lawful basis policy versioning](../../E27-Clinical-access-confidentiality-and-patient-rights/E27-Task-3-Implement-consent-and-lawful-basis-policy-versioning/E27-Task-3.md) — Updated consent changes applicable sharing while authorized required care access follows policy.
- [E27-T6 · Implement proxy and delegated access semantics](../../E27-Clinical-access-confidentiality-and-patient-rights/E27-Task-6-Implement-proxy-and-delegated-access-semantics/E27-Task-6.md) — Approved proxy sees allowed appointment but not restricted note.
- [E27-T7 · Implement subject access and disclosure review](../../E27-Clinical-access-confidentiality-and-patient-rights/E27-Task-7-Implement-subject-access-and-disclosure-review/E27-Task-7.md) — Synthetic patient request yields reviewed accessible records and redaction log.
- [E27-T8 · Implement retention legal hold and correction](../../E27-Clinical-access-confidentiality-and-patient-rights/E27-Task-8-Implement-retention-legal-hold-and-correction/E27-Task-8.md) — Approved correction preserves original record and current clinical view.
- [E7-T4 · Implement safeguarding information access workflow](../E7-Task-4-Implement-safeguarding-information-access-workflow/E7-Task-4.md) — Authorized safeguarding practitioner can view permitted note.

## Implementation and test procedure

1. Identify the public interface or local module this task owns. Translate the deliverable into a typed contract, explicit state transitions or a bounded algorithm as appropriate. Write an independently specified fixture for the worked example before coding; preserve its inputs and expected result.
2. Implement the stated behavior: Generate reviewed, redacted patient access packages; separate clinical retention and correction obligations. Keep the public interface documented, error paths explicit, and code integrated into the actual product entry point or named test harness.
3. Run the positive scenario below; inspect durable output, state or observed behavior rather than merely checking a successful return. Run the failure scenario independently, verify prohibited side effects did not occur, and add regression coverage at the owning boundary.
4. Exercise the real integration prerequisites, run affected suites and compare the result to the reference journey. If this is a contract/proof task, publish the reviewed specification, fixtures, measured results and support limits; do not fabricate a production implementation.

## Worked example / independent oracle

**Input and expected result:** Synthetic patient receives authorized record with audit and exclusions explained.

**Boundary input and expected result:** Third-party or legally restricted information is routed for review.

Capture exact fixture data, commands, revision and expected versus observed result. Where the contract is not yet settled, record the decision in the decision register and update contract fixtures before downstream implementation. Fixtures must not merely echo output generated by the system under test.

## Acceptance criteria

- [ ] Synthetic patient receives authorized record with audit and exclusions explained.
- [ ] Third-party or legally restricted information is routed for review.
- [ ] Public contract, regression tests and error behavior are documented; actual integration prerequisites pass. Any unsupported capabilities remain visibly unsupported.
- [ ] The relevant [release criteria](../../Release-criteria.md) and threat/safety constraints are met or explicitly identified as unverified. Do not check completion based only on a mocked or unexecuted test.

## Related work and ownership

- [E27-T2 · Implement field and resource sensitivity labeling](../../E27-Clinical-access-confidentiality-and-patient-rights/E27-Task-2-Implement-field-and-resource-sensitivity-labeling/E27-Task-2.md)
- [E27-T3 · Implement consent and lawful basis policy versioning](../../E27-Clinical-access-confidentiality-and-patient-rights/E27-Task-3-Implement-consent-and-lawful-basis-policy-versioning/E27-Task-3.md)
- [E27-T6 · Implement proxy and delegated access semantics](../../E27-Clinical-access-confidentiality-and-patient-rights/E27-Task-6-Implement-proxy-and-delegated-access-semantics/E27-Task-6.md)
- [E27-T7 · Implement subject access and disclosure review](../../E27-Clinical-access-confidentiality-and-patient-rights/E27-Task-7-Implement-subject-access-and-disclosure-review/E27-Task-7.md)
- [E27-T8 · Implement retention legal hold and correction](../../E27-Clinical-access-confidentiality-and-patient-rights/E27-Task-8-Implement-retention-legal-hold-and-correction/E27-Task-8.md)

Coordinate with the owners above if scope overlaps. Detailed engineering slices own their features; integration envelopes own compatibility and end-to-end evidence. A related-work link is not a hard dependency.

## Evidence and handoff

- Revision / review: _pending_
- Commands and fixture IDs: _pending_
- Positive and negative observed results: _pending_
- Integration evidence, unresolved limits, and changed contract versions: _pending_

### Direct dependants (start or completion)

- [E8-T1 · Implement encounter lifecycle](../../E8-Clinical-encounter-and-GP-workflow/E8-Task-1-Implement-encounter-lifecycle/E8-Task-1.md)
- [E16-T1 · Implement accessible patient timeline](../../E16-Patient-portal-and-proxy-access/E16-Task-1-Implement-accessible-patient-timeline/E16-Task-1.md)
- [E18-T1 · Implement secure role-scoped notification routing](../../E18-Operational-communications-and-notifications/E18-Task-1-Implement-secure-role-scoped-notification-routing/E18-Task-1.md)
- [E20-T1 · Implement tamper-evident audit event stream](../../E20-Audit-and-security-monitoring/E20-Task-1-Implement-tamper-evident-audit-event-stream/E20-Task-1.md)
- [E39-T1 · Qualify full local district journey](../../E39-Production-readiness-and-approvals/E39-Task-1-Qualify-full-local-district-journey/E39-Task-1.md)
