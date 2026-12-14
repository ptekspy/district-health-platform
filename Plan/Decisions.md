# Decision register

[Plan](README.md) · [Tasks](Tasks.md) · [Contributor guide](Working-on-a-task.md) · [Architecture](Architecture.md) · [Decisions](Decisions.md)

## Accepted product direction

A district-wide interoperable shared-care platform with separately owned native primary care, hospital, pharmacy, diagnostics and patient modules. Support incremental adoption and replacement through versioned clinical interfaces, rather than requiring a district-wide big-bang migration.

Shared clinical facts retain source authority, versions, uncertainty and explicit responsibility. Clinical safety is continuous. Native modules have separate approved scope and independently deployable boundaries. A year is a planning horizon, not a promise of district-wide replacement or accreditation.

These constraints supersede the previous plan where it conflicts. Engineering implementation choices remain proposals until reviewed. The new early contract epic [E24 · Clinical governance and interoperability architecture](E24-Clinical-governance-and-interoperability-architecture/E24.md) owns feasibility and formal interfaces.

## D1 · Clinical safety and jurisdiction

**Open for engineering verification.** Confirm applicable clinical safety governance, hazards, responsibilities and external approvals with specialists.

Owner: [E1-T1 · Map modular district care journeys and responsibilities](E1-District-scope-and-clinical-safety-foundations/E1-Task-1-Map-modular-district-care-journeys-and-responsibilities/E1-Task-1.md). Record accepted decision, rationale, fixtures, evidence, date and reviewers before adopting shared interfaces.
## D2 · Identity matching

**Open for engineering verification.** Choose exact-match rules, review thresholds and merge/unmerge evidence.

Owner: [E2-T1 · Model patient identity and identifiers](E2-Patient-identity-and-master-index/E2-Task-1-Model-patient-identity-and-identifiers/E2-Task-1.md). Record accepted decision, rationale, fixtures, evidence, date and reviewers before adopting shared interfaces.
## D3 · Interoperability profiles

**Open for engineering verification.** Verify current applicable FHIR and terminology profiles and integration conformance requirements.

Owner: [E4-T1 · Define canonical clinical resource mappings](E4-Interoperability-and-canonical-clinical-contracts/E4-Task-1-Define-canonical-clinical-resource-mappings/E4-Task-1.md). Record accepted decision, rationale, fixtures, evidence, date and reviewers before adopting shared interfaces.
## D4 · Consent and access

**Open for engineering verification.** Agree clinical purpose, confidentiality, proxy and emergency access policy with governance experts.

Owner: [E7-T1 · Model consent and lawful access policy](E7-Consent-confidentiality-and-information-governance/E7-Task-1-Model-consent-and-lawful-access-policy/E7-Task-1.md). Record accepted decision, rationale, fixtures, evidence, date and reviewers before adopting shared interfaces.
## D5 · Clinical deployment

**Open for engineering verification.** Obtain actual organization, safety, security, regulatory and data approvals before real patient use.

Owner: [E39-T1 · Qualify full local district journey](E39-Production-readiness-and-approvals/E39-Task-1-Qualify-full-local-district-journey/E39-Task-1.md). Record accepted decision, rationale, fixtures, evidence, date and reviewers before adopting shared interfaces.

## Cross-cutting open decisions

- Reference VM capabilities and benchmark hardware; capture actual evidence before claiming support.
- Shared contract versioning, schema migrations and data retention/recovery targets; decide early with domain owners.
- Final production provider and hosting region; defer procurement and provisioning until the terminal deployment epic.
- For regulated projects, qualified independent approval of scope, interfaces, safety, privacy and operational responsibilities; never substitute agent judgement for required approval.
