# E39-T1 · Qualify full local district journey

[Plan](../../README.md) · [Tasks](../../Tasks.md) · [Contributor guide](../../Working-on-a-task.md) · [Architecture](../../Architecture.md) · [Decisions](../../Decisions.md) · [E39 · Production readiness and approvals](../E39.md)

**Phase:** Local production readiness · **Ownership:** `release,safety` · **Kind:** integration

- [ ] Complete and verified

## Deliverable and implementation boundary

Execute patient, GP, hospital, pharmacy, lab, discharge, correction and downtime with synthetic data.

This is an integration envelope for the original plan. Reuse detailed task implementations; do not independently rebuild their interfaces or duplicate modules. Deliver the remaining original scope and the joined behavior. Read the actual checkout first. The [architecture contract](../../Architecture.md) and [decision register](../../Decisions.md) are normative for this plan; a proposed module path is not a mandate to create redundant code.

## Readiness to start

All implementation and qualification tasks in the preceding epics must be complete. The [dependency graph](../../Dependencies.json) enumerates every prerequisite.

- [E1 · District scope and clinical safety foundations](../../E1-District-scope-and-clinical-safety-foundations/E1.md)
- [E2 · Patient identity and master index](../../E2-Patient-identity-and-master-index/E2.md)
- [E3 · Organizations locations and staff directory](../../E3-Organizations-locations-and-staff-directory/E3.md)
- [E4 · Interoperability and canonical clinical contracts](../../E4-Interoperability-and-canonical-clinical-contracts/E4.md)
- [E5 · Longitudinal patient record](../../E5-Longitudinal-patient-record/E5.md)
- [E6 · Authentication and clinical access](../../E6-Authentication-and-clinical-access/E6.md)
- [E7 · Consent confidentiality and information governance](../../E7-Consent-confidentiality-and-information-governance/E7.md)
- [E8 · Clinical encounter and GP workflow](../../E8-Clinical-encounter-and-GP-workflow/E8.md)
- [E9 · Referrals and care coordination](../../E9-Referrals-and-care-coordination/E9.md)
- [E10 · Appointments and scheduling](../../E10-Appointments-and-scheduling/E10.md)
- [E11 · Hospital admissions and ward operations](../../E11-Hospital-admissions-and-ward-operations/E11.md)
- [E12 · Medication and prescribing workflow](../../E12-Medication-and-prescribing-workflow/E12.md)
- [E13 · Pharmacy and dispensing](../../E13-Pharmacy-and-dispensing/E13.md)
- [E14 · Laboratory and diagnostic results](../../E14-Laboratory-and-diagnostic-results/E14.md)
- [E15 · Imaging and external documents](../../E15-Imaging-and-external-documents/E15.md)
- [E16 · Patient portal and proxy access](../../E16-Patient-portal-and-proxy-access/E16.md)
- [E17 · Cross-organization messaging and integration](../../E17-Cross-organization-messaging-and-integration/E17.md)
- [E18 · Operational communications and notifications](../../E18-Operational-communications-and-notifications/E18.md)
- [E19 · Clinical operations and reporting](../../E19-Clinical-operations-and-reporting/E19.md)
- [E20 · Audit and security monitoring](../../E20-Audit-and-security-monitoring/E20.md)
- [E21 · Downtime continuity and recovery](../../E21-Downtime-continuity-and-recovery/E21.md)
- [E22 · Clinical verification and hazard testing](../../E22-Clinical-verification-and-hazard-testing/E22.md)
- [E23 · Performance interoperability and security qualification](../../E23-Performance-interoperability-and-security-qualification/E23.md)
- [E24 · Clinical governance and interoperability architecture](../../E24-Clinical-governance-and-interoperability-architecture/E24.md)
- [E25 · Master patient index and identity safety](../../E25-Master-patient-index-and-identity-safety/E25.md)
- [E26 · Interoperability and terminology infrastructure](../../E26-Interoperability-and-terminology-infrastructure/E26.md)
- [E27 · Clinical access confidentiality and patient rights](../../E27-Clinical-access-confidentiality-and-patient-rights/E27.md)
- [E28 · Shared care record and clinical event backbone](../../E28-Shared-care-record-and-clinical-event-backbone/E28.md)
- [E29 · Primary care native clinical workflows](../../E29-Primary-care-native-clinical-workflows/E29.md)
- [E30 · Referrals and care coordination depth](../../E30-Referrals-and-care-coordination-depth/E30.md)
- [E31 · Appointment and capacity management](../../E31-Appointment-and-capacity-management/E31.md)
- [E32 · Hospital patient administration and inpatient workflows](../../E32-Hospital-patient-administration-and-inpatient-workflows/E32.md)
- [E33 · Medication and prescribing safety depth](../../E33-Medication-and-prescribing-safety-depth/E33.md)
- [E34 · Pharmacy and dispensing native workflows](../../E34-Pharmacy-and-dispensing-native-workflows/E34.md)
- [E35 · Laboratory and diagnostics workflows](../../E35-Laboratory-and-diagnostics-workflows/E35.md)
- [E36 · Patient portal and communication safety](../../E36-Patient-portal-and-communication-safety/E36.md)
- [E37 · District operations migration and resilience](../../E37-District-operations-migration-and-resilience/E37.md)
- [E38 · Clinical qualification and domain acceptance](../../E38-Clinical-qualification-and-domain-acceptance/E38.md)

A verified contract or explicitly reviewed fixture is sufficient to start producer/consumer work where the implementation is not yet integrated. Record the fixture version and assumptions in your handoff. The start links above are hard prerequisites; integration links below must be real before completion.

## Integration prerequisites

- None.

## Implementation and test procedure

1. Identify the public interface or local module this task owns. Translate the deliverable into a typed contract, explicit state transitions or a bounded algorithm as appropriate. Write an independently specified fixture for the worked example before coding; preserve its inputs and expected result.
2. Implement the stated behavior: Execute patient, GP, hospital, pharmacy, lab, discharge, correction and downtime with synthetic data. Keep the public interface documented, error paths explicit, and code integrated into the actual product entry point or named test harness.
3. Run the positive scenario below; inspect durable output, state or observed behavior rather than merely checking a successful return. Run the failure scenario independently, verify prohibited side effects did not occur, and add regression coverage at the owning boundary.
4. Exercise the real integration prerequisites, run affected suites and compare the result to the reference journey. If this is a contract/proof task, publish the reviewed specification, fixtures, measured results and support limits; do not fabricate a production implementation.

## Worked example / independent oracle

**Input and expected result:** Independent tester sees consistent patient record and verified task ownership.

**Boundary input and expected result:** Missing or conflicting clinical data produces safe, explicit workflow.

Capture exact fixture data, commands, revision and expected versus observed result. Where the contract is not yet settled, record the decision in the decision register and update contract fixtures before downstream implementation. Fixtures must not merely echo output generated by the system under test.

## Acceptance criteria

- [ ] Independent tester sees consistent patient record and verified task ownership.
- [ ] Missing or conflicting clinical data produces safe, explicit workflow.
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

- [E39-T2 · Complete clinical safety and governance release gates](../E39-Task-2-Complete-clinical-safety-and-governance-release-gates/E39-Task-2.md)
