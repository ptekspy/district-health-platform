# District Health Platform · revised enterprise implementation plan

[Plan](README.md) · [Tasks](Tasks.md) · [Contributor guide](Working-on-a-task.md) · [Architecture](Architecture.md) · [Decisions](Decisions.md) · [Dependency graph](Dependencies.json) · [Release criteria](Release-criteria.md) · [Audit changes](Audit-changes.md)

**40 epics · 227 tasks.** Priority 3 (tied). Product ambition is enterprise-scale; the 15-engineer / 12-month baseline is a planning assumption, not a validated effort estimate. No code is implemented yet.

## Reference journey

Using synthetic data, a GP refers a verified patient to a hospital, responsibility is explicitly accepted, lab results and discharge medications are reconciled, pharmacy dispenses an authorized item, patient sees released records, and a simulated outage or correction preserves provenance and care ownership.

## Start parallel work

The following 11 tasks have no hard start dependencies. Several are independent architectural specifications and proof-of-feasibility experiments. Shared schema owners should agree fixtures before locking contracts. All start-ready items below are real separate outcomes, not artificially duplicated setup work.

- [E1-T1 · Map modular district care journeys and responsibilities](E1-District-scope-and-clinical-safety-foundations/E1-Task-1-Map-modular-district-care-journeys-and-responsibilities/E1-Task-1.md)
- [E1-T2 · Define clinical safety and information governance process](E1-District-scope-and-clinical-safety-foundations/E1-Task-2-Define-clinical-safety-and-information-governance-process/E1-Task-2.md)
- [E1-T3 · Build reproducible synthetic workspace](E1-District-scope-and-clinical-safety-foundations/E1-Task-3-Build-reproducible-synthetic-workspace/E1-Task-3.md)
- [E24-T1 · Define district scope and modular replacement strategy](E24-Clinical-governance-and-interoperability-architecture/E24-Task-1-Define-district-scope-and-modular-replacement-strategy/E24-Task-1.md)
- [E24-T2 · Create clinical safety lifecycle and hazard register](E24-Clinical-governance-and-interoperability-architecture/E24-Task-2-Create-clinical-safety-lifecycle-and-hazard-register/E24-Task-2.md)
- [E24-T3 · Define jurisdiction and standards register](E24-Clinical-governance-and-interoperability-architecture/E24-Task-3-Define-jurisdiction-and-standards-register/E24-Task-3.md)
- [E24-T4 · Define organizational accountability and care ownership](E24-Clinical-governance-and-interoperability-architecture/E24-Task-4-Define-organizational-accountability-and-care-ownership/E24-Task-4.md)
- [E24-T5 · Define source-of-truth and provenance contracts](E24-Clinical-governance-and-interoperability-architecture/E24-Task-5-Define-source-of-truth-and-provenance-contracts/E24-Task-5.md)
- [E24-T6 · Define district-wide trust and privacy architecture](E24-Clinical-governance-and-interoperability-architecture/E24-Task-6-Define-district-wide-trust-and-privacy-architecture/E24-Task-6.md)
- [E24-T7 · Define clinical usability and human factors baseline](E24-Clinical-governance-and-interoperability-architecture/E24-Task-7-Define-clinical-usability-and-human-factors-baseline/E24-Task-7.md)
- [E24-T8 · Define local-first operational topology](E24-Clinical-governance-and-interoperability-architecture/E24-Task-8-Define-local-first-operational-topology/E24-Task-8.md)

Use the graph for start and completion readiness. Its hard start critical path is 14 task layers; full completion graph has 53 layers including integration and the terminal launch gate. Layers are not calendar estimates.

## Schedule and execution

[E24 · Clinical governance and interoperability architecture](E24-Clinical-governance-and-interoperability-architecture/E24.md) is an **early** architecture epic despite its later numeric identifier. Do not read epic IDs as schedule order. Early security, feasibility and operations design are required, while actual hosting/provisioning waits for the final epic.

| Month | Indicative checkpoint |
| --- | --- |
| 1 | Contracts, threat model, feasibility and independent fixtures |
| 2 | Foundational stores, identity, protocol and integration proofs |
| 3 | First end-to-end vertical slice; start domain work in parallel |
| 4 | Core semantics and error handling |
| 5 | Expanded domain and compatibility functionality |
| 6 | Local reference journey, persistence and recovery |
| 7 | Independent feature modules and interoperable interfaces |
| 8 | Collaboration/orchestration/operations and boundary coverage |
| 9 | Compatibility, migration and extension depth |
| 10 | Performance, security, failure and recovery verification |
| 11 | Complete local qualification, review, external approvals where applicable |
| 12 | Final approved staging, rollout and deployment only |

## Epic directory

| Epic | Tasks | Phase |
| --- | ---: | --- |
| [E1 · District scope and clinical safety foundations](E1-District-scope-and-clinical-safety-foundations/E1.md) | 3 | Architecture and feasibility |
| [E2 · Patient identity and master index](E2-Patient-identity-and-master-index/E2.md) | 4 | Local implementation and qualification |
| [E3 · Organizations locations and staff directory](E3-Organizations-locations-and-staff-directory/E3.md) | 6 | Local implementation and qualification |
| [E4 · Interoperability and canonical clinical contracts](E4-Interoperability-and-canonical-clinical-contracts/E4.md) | 4 | Local implementation and qualification |
| [E5 · Longitudinal patient record](E5-Longitudinal-patient-record/E5.md) | 4 | Local implementation and qualification |
| [E6 · Authentication and clinical access](E6-Authentication-and-clinical-access/E6.md) | 4 | Local implementation and qualification |
| [E7 · Consent confidentiality and information governance](E7-Consent-confidentiality-and-information-governance/E7.md) | 4 | Local implementation and qualification |
| [E8 · Clinical encounter and GP workflow](E8-Clinical-encounter-and-GP-workflow/E8.md) | 4 | Local implementation and qualification |
| [E9 · Referrals and care coordination](E9-Referrals-and-care-coordination/E9.md) | 4 | Local implementation and qualification |
| [E10 · Appointments and scheduling](E10-Appointments-and-scheduling/E10.md) | 4 | Local implementation and qualification |
| [E11 · Hospital admissions and ward operations](E11-Hospital-admissions-and-ward-operations/E11.md) | 4 | Local implementation and qualification |
| [E12 · Medication and prescribing workflow](E12-Medication-and-prescribing-workflow/E12.md) | 4 | Local implementation and qualification |
| [E13 · Pharmacy and dispensing](E13-Pharmacy-and-dispensing/E13.md) | 4 | Local implementation and qualification |
| [E14 · Laboratory and diagnostic results](E14-Laboratory-and-diagnostic-results/E14.md) | 4 | Local implementation and qualification |
| [E15 · Imaging and external documents](E15-Imaging-and-external-documents/E15.md) | 4 | Local implementation and qualification |
| [E16 · Patient portal and proxy access](E16-Patient-portal-and-proxy-access/E16.md) | 4 | Local implementation and qualification |
| [E17 · Cross-organization messaging and integration](E17-Cross-organization-messaging-and-integration/E17.md) | 4 | Local implementation and qualification |
| [E18 · Operational communications and notifications](E18-Operational-communications-and-notifications/E18.md) | 4 | Local implementation and qualification |
| [E19 · Clinical operations and reporting](E19-Clinical-operations-and-reporting/E19.md) | 4 | Local implementation and qualification |
| [E20 · Audit and security monitoring](E20-Audit-and-security-monitoring/E20.md) | 4 | Local implementation and qualification |
| [E21 · Downtime continuity and recovery](E21-Downtime-continuity-and-recovery/E21.md) | 4 | Local implementation and qualification |
| [E22 · Clinical verification and hazard testing](E22-Clinical-verification-and-hazard-testing/E22.md) | 4 | Local implementation and qualification |
| [E23 · Performance interoperability and security qualification](E23-Performance-interoperability-and-security-qualification/E23.md) | 4 | Local implementation and qualification |
| [E24 · Clinical governance and interoperability architecture](E24-Clinical-governance-and-interoperability-architecture/E24.md) | 8 | Architecture and feasibility |
| [E25 · Master patient index and identity safety](E25-Master-patient-index-and-identity-safety/E25.md) | 8 | Local implementation and qualification |
| [E26 · Interoperability and terminology infrastructure](E26-Interoperability-and-terminology-infrastructure/E26.md) | 9 | Local implementation and qualification |
| [E27 · Clinical access confidentiality and patient rights](E27-Clinical-access-confidentiality-and-patient-rights/E27.md) | 8 | Local implementation and qualification |
| [E28 · Shared care record and clinical event backbone](E28-Shared-care-record-and-clinical-event-backbone/E28.md) | 8 | Local implementation and qualification |
| [E29 · Primary care native clinical workflows](E29-Primary-care-native-clinical-workflows/E29.md) | 9 | Local implementation and qualification |
| [E30 · Referrals and care coordination depth](E30-Referrals-and-care-coordination-depth/E30.md) | 8 | Local implementation and qualification |
| [E31 · Appointment and capacity management](E31-Appointment-and-capacity-management/E31.md) | 6 | Local implementation and qualification |
| [E32 · Hospital patient administration and inpatient workflows](E32-Hospital-patient-administration-and-inpatient-workflows/E32.md) | 10 | Local implementation and qualification |
| [E33 · Medication and prescribing safety depth](E33-Medication-and-prescribing-safety-depth/E33.md) | 10 | Local implementation and qualification |
| [E34 · Pharmacy and dispensing native workflows](E34-Pharmacy-and-dispensing-native-workflows/E34.md) | 8 | Local implementation and qualification |
| [E35 · Laboratory and diagnostics workflows](E35-Laboratory-and-diagnostics-workflows/E35.md) | 9 | Local implementation and qualification |
| [E36 · Patient portal and communication safety](E36-Patient-portal-and-communication-safety/E36.md) | 7 | Local implementation and qualification |
| [E37 · District operations migration and resilience](E37-District-operations-migration-and-resilience/E37.md) | 10 | Local implementation and qualification |
| [E38 · Clinical qualification and domain acceptance](E38-Clinical-qualification-and-domain-acceptance/E38.md) | 10 | Local implementation and qualification |
| [E39 · Production readiness and approvals](E39-Production-readiness-and-approvals/E39.md) | 3 | Local production readiness |
| [E40 · Hosting and final clinical deployment](E40-Hosting-and-final-clinical-deployment/E40.md) | 3 | Final hosting and deployment |

## Product constraints

TypeScript/pnpm/PostgreSQL baseline; CPU-only, no AI/ML or GPU. Local synthetic organization simulators. Clinical specialists, safety officers, data governance and actual applicable external approvals must participate; no live patient data or unauthorized clinical interfaces.

Shared clinical facts retain source authority, versions, uncertainty and explicit responsibility. Clinical safety is continuous. Native modules have separate approved scope and independently deployable boundaries. A year is a planning horizon, not a promise of district-wide replacement or accreditation.

Local qualification is [E39 · Production readiness and approvals](E39-Production-readiness-and-approvals/E39.md); final hosting is [E40 · Hosting and final clinical deployment](E40-Hosting-and-final-clinical-deployment/E40.md). Read [release criteria](Release-criteria.md) before making support claims.
