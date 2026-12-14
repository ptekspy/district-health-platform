# E9-T3 · Implement cross-organization care tasks

[Plan](../../README.md) · [Tasks](../../Tasks.md) · [Contributor guide](../../Working-on-a-task.md) · [Architecture](../../Architecture.md) · [Decisions](../../Decisions.md) · [E9 · Referrals and care coordination](../E9.md)

**Phase:** Local implementation and qualification · **Ownership:** `packages/referrals` · **Kind:** integration

- [ ] Complete and verified

## Deliverable and implementation boundary

Assign owner, due date, handoff, escalation and completion evidence.

This is an integration envelope for the original plan. Reuse detailed task implementations; do not independently rebuild their interfaces or duplicate modules. Deliver the remaining original scope and the joined behavior. Read the actual checkout first. The [architecture contract](../../Architecture.md) and [decision register](../../Decisions.md) are normative for this plan; a proposed module path is not a mandate to create redundant code.

## Readiness to start

- [E1-T3 · Build reproducible synthetic workspace](../../E1-District-scope-and-clinical-safety-foundations/E1-Task-3-Build-reproducible-synthetic-workspace/E1-Task-3.md) — Clean CPU-only VM runs repeatable synthetic tests without Docker.
- [E24-T4 · Define organizational accountability and care ownership](../../E24-Clinical-governance-and-interoperability-architecture/E24-Task-4-Define-organizational-accountability-and-care-ownership/E24-Task-4.md) — Referral transfer retains sender responsibility until accepted by named recipient.
- [E24-T5 · Define source-of-truth and provenance contracts](../../E24-Clinical-governance-and-interoperability-architecture/E24-Task-5-Define-source-of-truth-and-provenance-contracts/E24-Task-5.md) — External corrected lab result remains traceable to original and source system.

A verified contract or explicitly reviewed fixture is sufficient to start producer/consumer work where the implementation is not yet integrated. Record the fixture version and assumptions in your handoff. The start links above are hard prerequisites; integration links below must be real before completion.

## Integration prerequisites

- [E9-T2 · Implement referral lifecycle and work queues](../E9-Task-2-Implement-referral-lifecycle-and-work-queues/E9-Task-2.md) — Both GP and hospital see same status and next required action.
- [E30-T1 · Implement referral eligibility and payload contract](../../E30-Referrals-and-care-coordination-depth/E30-Task-1-Implement-referral-eligibility-and-payload-contract/E30-Task-1.md) — GP sends complete synthetic referral with versioned supporting data.
- [E30-T2 · Implement referral receipt and validation](../../E30-Referrals-and-care-coordination-depth/E30-Task-2-Implement-referral-receipt-and-validation/E30-Task-2.md) — Hospital receives referral and assigns triage queue.
- [E30-T3 · Implement triage and priority review](../../E30-Referrals-and-care-coordination-depth/E30-Task-3-Implement-triage-and-priority-review/E30-Task-3.md) — Specialist requests missing investigation then accepts amended referral.
- [E30-T4 · Implement referral state transitions and deadlines](../../E30-Referrals-and-care-coordination-depth/E30-Task-4-Implement-referral-state-transitions-and-deadlines/E30-Task-4.md) — Accepted referral links responsible specialty and target date.
- [E30-T5 · Implement referral rerouting and cross-org handover](../../E30-Referrals-and-care-coordination-depth/E30-Task-5-Implement-referral-rerouting-and-cross-org-handover/E30-Task-5.md) — Redirected referral remains owned until new team accepts.
- [E30-T6 · Implement longitudinal care plan and tasks](../../E30-Referrals-and-care-coordination-depth/E30-Task-6-Implement-longitudinal-care-plan-and-tasks/E30-Task-6.md) — Shared plan coordinates GP and hospital follow-up tasks.
- [E30-T7 · Implement task escalation and coverage](../../E30-Referrals-and-care-coordination-depth/E30-Task-7-Implement-task-escalation-and-coverage/E30-Task-7.md) — Absent clinician's overdue task routes to authorized cover team.
- [E30-T8 · Implement discharge-to-primary-care handoff](../../E30-Referrals-and-care-coordination-depth/E30-Task-8-Implement-discharge-to-primary-care-handoff/E30-Task-8.md) — GP receives task and reconciles medication changes.
- [E9-T4 · Implement referral attachments and redaction review](../E9-Task-4-Implement-referral-attachments-and-redaction-review/E9-Task-4.md) — Receiver accesses authorized supporting documents only.

## Implementation and test procedure

1. Identify the public interface or local module this task owns. Translate the deliverable into a typed contract, explicit state transitions or a bounded algorithm as appropriate. Write an independently specified fixture for the worked example before coding; preserve its inputs and expected result.
2. Implement the stated behavior: Assign owner, due date, handoff, escalation and completion evidence. Keep the public interface documented, error paths explicit, and code integrated into the actual product entry point or named test harness.
3. Run the positive scenario below; inspect durable output, state or observed behavior rather than merely checking a successful return. Run the failure scenario independently, verify prohibited side effects did not occur, and add regression coverage at the owning boundary.
4. Exercise the real integration prerequisites, run affected suites and compare the result to the reference journey. If this is a contract/proof task, publish the reviewed specification, fixtures, measured results and support limits; do not fabricate a production implementation.

## Worked example / independent oracle

**Input and expected result:** Discharge follow-up reaches correct GP team and is acknowledged.

**Boundary input and expected result:** Unowned or overdue safety-critical task is escalated under reviewed policy.

Capture exact fixture data, commands, revision and expected versus observed result. Where the contract is not yet settled, record the decision in the decision register and update contract fixtures before downstream implementation. Fixtures must not merely echo output generated by the system under test.

## Acceptance criteria

- [ ] Discharge follow-up reaches correct GP team and is acknowledged.
- [ ] Unowned or overdue safety-critical task is escalated under reviewed policy.
- [ ] Public contract, regression tests and error behavior are documented; actual integration prerequisites pass. Any unsupported capabilities remain visibly unsupported.
- [ ] The relevant [release criteria](../../Release-criteria.md) and threat/safety constraints are met or explicitly identified as unverified. Do not check completion based only on a mocked or unexecuted test.

## Related work and ownership

- [E30-T1 · Implement referral eligibility and payload contract](../../E30-Referrals-and-care-coordination-depth/E30-Task-1-Implement-referral-eligibility-and-payload-contract/E30-Task-1.md)
- [E30-T2 · Implement referral receipt and validation](../../E30-Referrals-and-care-coordination-depth/E30-Task-2-Implement-referral-receipt-and-validation/E30-Task-2.md)
- [E30-T3 · Implement triage and priority review](../../E30-Referrals-and-care-coordination-depth/E30-Task-3-Implement-triage-and-priority-review/E30-Task-3.md)
- [E30-T4 · Implement referral state transitions and deadlines](../../E30-Referrals-and-care-coordination-depth/E30-Task-4-Implement-referral-state-transitions-and-deadlines/E30-Task-4.md)
- [E30-T5 · Implement referral rerouting and cross-org handover](../../E30-Referrals-and-care-coordination-depth/E30-Task-5-Implement-referral-rerouting-and-cross-org-handover/E30-Task-5.md)
- [E30-T6 · Implement longitudinal care plan and tasks](../../E30-Referrals-and-care-coordination-depth/E30-Task-6-Implement-longitudinal-care-plan-and-tasks/E30-Task-6.md)
- [E30-T7 · Implement task escalation and coverage](../../E30-Referrals-and-care-coordination-depth/E30-Task-7-Implement-task-escalation-and-coverage/E30-Task-7.md)
- [E30-T8 · Implement discharge-to-primary-care handoff](../../E30-Referrals-and-care-coordination-depth/E30-Task-8-Implement-discharge-to-primary-care-handoff/E30-Task-8.md)

Coordinate with the owners above if scope overlaps. Detailed engineering slices own their features; integration envelopes own compatibility and end-to-end evidence. A related-work link is not a hard dependency.

## Evidence and handoff

- Revision / review: _pending_
- Commands and fixture IDs: _pending_
- Positive and negative observed results: _pending_
- Integration evidence, unresolved limits, and changed contract versions: _pending_

### Direct dependants (start or completion)

- [E10-T1 · Implement slot and resource calendar](../../E10-Appointments-and-scheduling/E10-Task-1-Implement-slot-and-resource-calendar/E10-Task-1.md)
- [E16-T1 · Implement accessible patient timeline](../../E16-Patient-portal-and-proxy-access/E16-Task-1-Implement-accessible-patient-timeline/E16-Task-1.md)
- [E18-T1 · Implement secure role-scoped notification routing](../../E18-Operational-communications-and-notifications/E18-Task-1-Implement-secure-role-scoped-notification-routing/E18-Task-1.md)
- [E19-T1 · Implement service operations dashboards](../../E19-Clinical-operations-and-reporting/E19-Task-1-Implement-service-operations-dashboards/E19-Task-1.md)
- [E22-T1 · Build independent clinical journey truth set](../../E22-Clinical-verification-and-hazard-testing/E22-Task-1-Build-independent-clinical-journey-truth-set/E22-Task-1.md)
- [E39-T1 · Qualify full local district journey](../../E39-Production-readiness-and-approvals/E39-Task-1-Qualify-full-local-district-journey/E39-Task-1.md)
