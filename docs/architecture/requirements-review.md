# Enterprise architect review of requirements v0.1

**Reviewer:** Enterprise architect. **Reviewed:** `docs/requirements/requirements.md` (draft v0.1). **Date:** 2026-11-29.
**Basis:** TOGAF Architecture Development Method (ADM), scaled for one application. This is a working review, not a formal TOGAF assessment.
**Status of everything below:** Proposed. Nothing is confirmed until the founder approves it.

TTPower is a fictional company. Its plant, customers and all data are fictional or simulated.

## Verdict

The requirements are **not yet TOGAF-aligned**. They are a sound start on one part of the framework (requirements with IDs, priorities and acceptance checks) but are missing the Preliminary and Architecture Vision artifacts, most of the Business Architecture, and the data requirements the architecture phases need.

16 findings: 4 High, 7 Medium, 5 Low. Fix the 4 High findings before any diagram is drawn, because they change what the diagrams show.

## TOGAF alignment scorecard

| ADM element | Present? | Gap | Action |
| --- | --- | --- | --- |
| Preliminary: architecture principles | Missing | None written, so design trade-offs have no basis | Adopt or amend the proposed principles below |
| A: stakeholder map | Missing | Nobody is named as owning or caring about a requirement | Product owner drafts |
| A: drivers, goals, objectives | Partly | Success metric exists in the company doc but no goal IDs link to requirements | Add goals G-01 and up, link requirements |
| A: scope, constraints, assumptions | Partly | Four assumptions, no scope statement, no constraints (AWS only, own-account testing, budget, fictional) | Add scope and constraints tables |
| A: value proposition and vision | In company doc only | Not linked to the requirements | Link in the vision page |
| B: baseline, target, gaps | Missing | How customers learn about outages today is not described | Describe baseline, target, gap list |
| B: roles and actors | Present | Non-human actors missing (grid partner, chatbot, simulator, notification provider) | Add an actor catalogue |
| B: business services and value stream | Missing | No list of what the business does for customers | Add service catalogue and value stream |
| B: scenarios and user stories | Missing | No stories or personas | Write from the role table |
| Requirements Management: requirements specification | Present | Needs the fixes in the findings | Revise to v0.2 |
| Requirements Management: ID, priority, status, source | Partly | ID and priority present. Status is global, not per row. Source, owner and rationale missing | Add columns |
| Requirements Management: traceability | Missing | No link from goal to requirement to story | Add trace columns |
| Requirements Management: change control | Missing | No change log or impact assessment | Add change log, require impact assessment |
| Inputs to data architecture | Missing | No data entities, ownership, classification, retention, volumes | See R-03 |
| Inputs to application and technology architecture | Missing | No integration, environment or sizing requirements | See R-07 and R-11 |

## Findings

| ID | Severity | Finding | Why it matters | Fix |
| --- | --- | --- | --- | --- |
| R-01 | High | No requirement has a source. No goal or stakeholder drives any row. | Nothing can be challenged, traced or dropped on business grounds | Add stakeholder map and goals, add a Source column |
| R-02 | High | How supply status is decided is undefined. FR-SUP-01 shows normal, reduced or interrupted. FR-OUT-01 has an operator declare outages. FR-OPS-01 shows readings. Is status derived from readings, set by the operator, or both? | It decides whether the core of the system is processing readings or recording operator decisions, and what "accurate" means | Founder decides (Q1), then add a status requirement with thresholds or override rules |
| R-03 | High | No data requirements. Only audit retention is stated. | The data architecture phase cannot start without entities, ownership, classification, retention and volume | Add a data requirements table, starting with the entity list below |
| R-04 | High | Staff who see across organisations are not treated as a separate kind of user. The operator and admin work across both customers while FR-TEN-02 says Customer A never sees Customer B. | This is the most likely path to the company-ending failure. Two kinds of principal (tied to one organisation, and platform-wide) need explicit requirements | Add requirements for platform-wide access: which roles, which data, always logged (Q2) |
| R-05 | Medium | FR-DAT-02 says every reading belongs to one site and one organisation. Generators are plant assets and may supply several customers. | The data model would be wrong if one generator feeds two organisations | Model generator readings as plant data, with per-site supply derived from them (Q3) |
| R-06 | Medium | FR-TEN-02 ("can never ... work out anything about") cannot be tested as written. | An untestable rule cannot be built or verified | Split into testable rules: no listing, no retrieval by guessing an ID, the same response for "not yours" and "does not exist", no other-organisation data in counts, search results or error messages |
| R-07 | Medium | No sizing numbers. NFR-PER-01's 20-user test has no basis, and NFR-SCL-01 gives organisations and sites but not users, generators or reading frequency. | Infrastructure and cost cannot be estimated without volumes | Add users per organisation, concurrent users, generators per site, reading interval (Q5) |
| R-08 | Medium | NFR-TIM-01 has no measurement points. Does the clock start when the operator saves or when the outage begins, and end when the page updates or the notification sends? NFR-AVL-01 allows about 3.6 hours of downtime a month at 99.5%, which could fall during an outage, when the status page matters most. | Targets that cannot be measured cannot be tested | Define start and end events. Add a stricter availability target during declared outages |
| R-09 | Medium | Approval states are hidden. FR-OUT-06 (supervisor sign-off), FR-BOT-02 (approved ticket) and FR-BOT-01 ("approved procedures") all imply draft and approved states, but FR-OPS-04 has upload and retire with no approve step. | Adding approval later would change the data model | Record a draft/approved/retired state requirement now, even if version 1 does not use it |
| R-10 | Medium | No baseline, target or gap. | You cannot show the app solves the problem, or judge the smallest useful version | Describe how customers learn of outages today, the target, and the gap |
| R-11 | Medium | No integration or environment requirements: notification provider (FR-OUT-05), partner API format and versioning, sign-in, and separate development, test and production environments. | Phase D inputs are missing, and security testing needs a safe separate environment | Add integration and environment requirements |
| R-12 | Low | FR-DAT-01 generates readings but nothing lets you create outages or fault conditions on demand, or seed two organisations repeatably. | The project's purpose includes testing, so the simulator must support it | Add a simulator control requirement |
| R-13 | Low | FR-ACC-02 combines two requirements. FR-OUT-05 introduces contact details (personal data) against NFR-PRV-01 without saying they are simulated. "Admin" and "Customer admin" are easy to confuse. | Wording that invites mistakes | Split FR-ACC-02, state contact details are simulated, rename Admin to Platform admin |
| R-14 | Low | No tenant lifecycle: nothing for disabling or removing an organisation and its data. FR-ACC-05 covers creation only. | Isolation must hold at the end of a customer's life too | Add onboarding and offboarding requirements |
| R-15 | Low | No regulatory position. TTPower is fictional, but a utility invites the question. | An unstated position gets assumed | State as a constraint that no real regulatory compliance is claimed |
| R-16 | Low | The file is v0.1 with no change log. | Requirements management needs change history | Add a change log |

## What to keep

- Every requirement has an ID, priority and a testable acceptance check.
- Assumptions and open questions are logged, and targets are labelled as proposals.
- Growth notes sit apart from design.
- Later roles are clearly separated from version 1.
- The role table records each role's front door and scope.

## Proposed principles

For founder approval. Each principle has a rationale and what it means for the design.

| ID | Principle | Rationale | Implication |
| --- | --- | --- | --- |
| P-01 | Tenant isolation by default: every request, record and file belongs to one organisation, and access is denied unless the organisation matches | One customer seeing another's data ends the company | Organisation on every row, token and file path. Isolation tests in every build |
| P-02 | Deny by default and least privilege | Ten roles with different needs | Each role gets only what the role table allows. Platform-wide access is explicit and logged |
| P-03 | Everything important is audited | Trust and investigation | An audit event for every sign-in and state change. The log cannot be altered |
| P-04 | Simulated data only | The company is fictional | No real data in any environment |
| P-05 | Secure design before build | Cheaper to fix on paper than in code | Security requirements are in the repository before tickets are created |
| P-06 | Rebuildable from code | Cost control and safe testing | Environments are defined as code and can be torn down and rebuilt |
| P-07 | Prefer managed services over custom-built | One person maintains it | Custom components only where a requirement forces them |

## Draft data entities

A first list for the data requirements table. Classification uses public, internal or customer-confidential. Retention and volume are open.

| Entity | Tied to one organisation? | Classification (proposed) | Note |
| --- | --- | --- | --- |
| Organisation | It is the tenant | Internal | Customer A and Customer B |
| Site | Yes | Customer-confidential | Belongs to one organisation |
| Generator | No, plant asset | Internal | May supply several sites (R-05) |
| Generator reading | No, plant data | Internal | Customers see derived per-site figures, not raw readings |
| Site supply status | Yes | Customer-confidential | Derived or set, per Q1 |
| Outage | Via affected sites | Customer-confidential | An outage may affect both organisations, each sees only its own sites |
| Outage update | Via affected sites | Customer-confidential | Author and time recorded |
| User and role assignment | Customers yes, staff no | Internal | Roles set only by the platform admin |
| Audit event | Recorded per organisation where relevant | Internal | Cannot be edited |
| Partner key | No | Internal | Scope open (OQ-05) |
| Maintenance job, safety procedure, inspection report, chatbot conversation | Open | Open | Later, decide with the later roles |

## Questions for you

1. Is supply status worked out automatically from the simulated readings, set by the control room operator, or both? (R-02)
2. Which staff roles may see both organisations' data, and should the operator always act on one organisation at a time? (R-04)
3. Can one generator supply both customers? (R-05)
4. Do you approve principles P-01 to P-07, or want any changed or removed?
5. What sizes should we design for: users per organisation, sites per organisation, generators per site, and how often readings arrive? (R-07)

## Next steps

1. You answer the questions above.
2. The product owner revises the requirements to v0.2 with stakeholders, goals, principles, baseline and target, user stories, traceability, data requirements and the fixes above.
3. The enterprise architect proposes a diagram plan (user journeys, data flows, high-level design) for your approval before drawing anything.
4. The AI security engineer challenges the requirements and the design.

## Update after the power plant engineer advisor review

The founder is not a power plant specialist, so the domain questions above were answered by the power plant engineer advisor (`docs/advisory/power-plant-engineer-review.md`). Those answers are Proposed until the founder accepts them. Requirements v0.2 applies them and the findings in this review.

| Finding | Status in v0.2 |
| --- | --- |
| R-01 No source | Fixed: stakeholders, goals and a Source column added |
| R-02 Status determination | Answered: derived from telemetry and confirmed by the operator (FR-SUP-05) |
| R-03 Data requirements | Partly fixed: entity table and sizes added. Retention beyond the stated periods is still open |
| R-04 Staff across organisations | Fixed: FR-TEN-05, FR-ACC-09 and the roles table |
| R-05 Reading ownership | Fixed: supply points added, generator data belongs to the plant (FR-DAT-02) |
| R-06 FR-TEN-02 untestable | Fixed: split into FR-TEN-02 to FR-TEN-04 |
| R-07 Sizing | Fixed with starting assumptions (A6) |
| R-08 Measurement points | Fixed in NFR-TIM-01 and NFR-AVL-01 |
| R-09 Approval states | Partly fixed: procedure states in FR-OPS-04 and outage states in FR-OUT-02. Ticket approval states still to design |
| R-10 Baseline and target | Fixed, with the baseline marked as assumed (OQ-09) |
| R-11 Integration and environments | Partly fixed: NFR-ENV-01 added. Integration details wait for the diagrams |
| R-12 to R-16 | Fixed in v0.2 |

Still to do before design: user stories and personas, the diagram plan, and the AI security engineer's review.
