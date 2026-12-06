# TTPower: Founder Decision Pack

**Status:** DRAFT. Founder decisions recorded 2026-12-05 (section 10) and 2026-12-06 (section 11). `requirements.md` is not yet updated, so it is still all Proposed.
**Date:** 2026-12-03. **Prepared by:** Product owner (TOGAF-aligned), challenging as the Founder role would.
**Built from:** `docs/requirements/requirements.md` (v0.2), `docs/architecture/requirements-review.md`, `docs/advisory/power-plant-engineer-review.md`, `docs/requirements/backlog-for-jira.md`.

TTPower is a fictional energy and utilities company. Its plant, customers and all data are fictional or simulated. Where this pack does not know something, it says **unknown**. It invents no business fact and no power plant operating fact.

This pack does not change `requirements.md` or the backlog, creates no Jira tickets, writes no code and creates no Confluence pages. Sections 1 to 9 are the original review of 2026-12-03 and are kept as written. Section 10 records your decisions. When you decide, the product owner records it in `requirements.md` through an impact assessment. This file is not edited to say Approved.

## 1. Executive summary

**Where things stand.** Requirements v0.2 holds 78 requirements (36 Must, 22 Should, 6 Could, 14 Later), every one Proposed. None of the ten open questions has been answered by you. Eight have a proposal from the AI power plant engineer advisor. OQ-06 and OQ-09 are explicitly yours. The AI security engineer has not started its review, so no tickets or code may begin.

**What this pack found.**

- **33 decisions need you.** 24 are business decisions. 9 are mixed: you set the policy and the architect or security engineer designs the implementation. 14 also need domain validation. None is purely technical. Technical choices are in section 9 and are not asked of you.
- **The biggest scope question is the chatbot.** The project's purpose is learning AI security (G-06), but the whole AI chatbot epic (E9, 7 items) is Later, and the chatbot is staff-only while version 1 has no staff role that uses it (D-27, X-03).
- **One open question is already decided in effect.** FR-ACC-08 (Must) says staff sign in on the admin portal, which settles OQ-01 while it is still listed as Proposed (X-01).
- **Two requirements conflict.** The platform admin may not see operational data (FR-ACC-09) but runs simulator controls that create outages (FR-DAT-03) (X-02).
- **The architect's 16 findings:** 8 addressed, 8 partially addressed, 0 unresolved. **The advisor's 15 findings:** 11 addressed, 3 partially addressed, 1 unresolved (A-15, the open questions themselves). "Addressed" means text exists in a Proposed document. It does not mean accepted by you or validated.
- **Nothing domain-related has been validated by a qualified person.** The advisor is an AI role working from general knowledge. Section 6.3 lists 16 domain claims and numbers with no recorded source or validation.
- **Traceability has gaps.** NFR rows have no Source column. The backlog's goal links for NFRs were assigned by the generator. Its open-question dependency table lists 4 items. Five open questions (OQ-05, OQ-07, OQ-08, OQ-09, OQ-10) are referenced by no requirement ID.
- **The review chain overstates progress.** Requirements line 16 says the architect's findings were "applied", but 8 of 16 are only partly addressed.

**How this pack was prepared.** The product owner skill was loaded. The Founder skill is not in the saved skills list in this session, so I followed the behaviour it was written to have: ask, challenge weak ideas, never assume, never pretend the company is real.

## 2. Current project scope

| Area | Version 1 as written in v0.2 | Later or not in scope | IDs |
| --- | --- | --- | --- |
| Product | Customer website, admin portal, back-end API, simulated plant data, audit log | Chatbot, partner API (Could) | Scope text, services table |
| Out of scope | Controlling real equipment, real data, real regulation | | C-02, C-05, C-06 |
| Roles | Customer user, customer admin, control room operator, platform admin | Maintenance engineer, shift supervisor, safety officer, plant manager, auditor, executive | A1, roles table |
| Front doors | Public website (customers), admin portal (staff) | | FR-ACC-02, FR-ACC-08 |
| Must-have function | Accounts and MFA, tenant isolation, supply status per supply point, outage lifecycle, telemetry view, audit log, simulated data, no command path to plant | | FR-ACC-01 to -05, -08, -09; FR-TEN-01 to -05; FR-SUP-01, -04, -05; FR-OUT-01 to -03, -07; FR-OPS-01; FR-AUD-01; FR-DAT-01, -02, -04 |
| Could | Email notifications, reliability reporting, partner API, accessibility target | | FR-OUT-05, FR-OPS-07, FR-API-01 to -03, NFR-ACC-01 |
| Later | Maintenance jobs, inspection reports, controlled safety procedures, chatbot, supervisor sign-off, plant manager, auditor and executive views | | FR-OPS-02 to -06, FR-BOT-01 to -05, FR-OUT-06, FR-AUD-02 |
| Constraints | AWS only. Fictional. Own-account testing. One builder, limited budget. No regulation claimed. No real plant system | | C-01 to C-06 |

**Counts:** 78 items. 36 Must, 22 Should, 6 Could, 14 Later. 52 functional, 26 non-functional.

**Review chain (from requirements v0.2)**

| Role | Status |
| --- | --- |
| Product owner | v0.2 drafted. User stories and personas not written |
| Power plant engineer advisor | v0.1 reviewed. Advice applied in v0.2 as Proposed |
| Enterprise architect | v0.1 reviewed. Diagram plan not started |
| AI security engineer | NOT STARTED. Must review before tickets and code |
| Founder | Nothing approved yet |

**Does not exist yet:** user stories, personas, a diagram plan, a threat model, security requirements, Confluence pages, Jira tickets, and any code.

## 3. Open Questions OQ-01 to OQ-10

Each block shows the question, the current proposal, my recommendation and what it means. "Domain check" means the answer rests on power plant or utility practice that no qualified person has validated.

### OQ-01 Which front door does the control room operator use?

| Field | Content |
| --- | --- |
| Where it appears | Roles table, FR-ACC-02, FR-ACC-08, advisor answers table |
| Decision type | Mixed. You set who gets which access path. The architect and security engineer design it |
| Current proposal | Admin portal (advisor proposal) |
| Recommendation | Confirm that all staff, including the operator, use the separate admin portal |
| Reasoning | FR-ACC-08 (Must) already says staff sign in on the admin portal, and the operator is staff. The operator writes the outage text customers rely on (FR-OUT-02), so staff functions should stay off the public site |
| Business impact | No extra product surface, because the admin portal is needed in version 1 for the platform admin (FR-ACC-05). Customers never see staff tools |
| Operational implications | Operators need MFA (FR-ACC-03). The platform admin handles their accounts. What happens if an operator cannot sign in during an outage is not defined (unknown) |
| Risks | The admin portal becomes a higher-value target (security review). Operator lock-out during an outage |
| Alternatives | Operator on the public website with role-based staff features: one fewer front door, but staff and customers share an exposed entry point |
| Domain check | Low. How a real control room handles sign-in is unknown to this pack |
| Founder decision | Recorded in section 10 and the register (D-01) |

### OQ-02 Who may use the chatbot?

| Field | Content |
| --- | --- |
| Where it appears | FR-BOT-01 to FR-BOT-05, chatbot heading in requirements, advisor answers table |
| Decision type | Business |
| Current proposal | Staff only, in a later version |
| Recommendation | Staff only, if and when the chatbot is built. Decide separately whether it belongs in version 1 (D-27) |
| Reasoning | The chatbot answers from safety procedures, which are internal documents (FR-BOT-01). What customers want from an assistant is unknown, since no customer research is recorded. A smaller audience reduces exposure paths (FR-BOT-03) |
| Business impact | No customer-facing AI. A contradiction to note: every staff user of the chatbot is a Later role (maintenance engineer, safety officer), so version 1 has nobody to use it |
| Operational implications | Someone must maintain the approved procedure set (FR-OPS-04, Later) |
| Risks | Staff treating the chatbot as an authority (A-09). Prompt injection (NFR-SEC-07, security review) |
| Alternatives | Customers also get a limited assistant. Drop the chatbot |
| Domain check | Low. Whether safety procedures may be exposed to anyone beyond staff is a policy choice for this fictional company |
| Founder decision | Recorded in section 10 and the register (D-02) |

### OQ-03 How far back should history go?

| Field | Content |
| --- | --- |
| Where it appears | FR-SUP-03, FR-OUT-04, data requirements retention line |
| Decision type | Business. Storage design belongs to the architect |
| Current proposal | 12 months of outages and daily summaries, 30 days of detailed readings |
| Recommendation | Keep as a provisional placeholder and revisit after the architect gives a cost view. It has no customer evidence behind it |
| Reasoning | What customers need to look back at is unknown. Longer history costs more storage and exposes more data. FR-OPS-07 reports "for each organisation and period" without saying which periods |
| Business impact | Defines what customers can review and what support questions can be answered |
| Operational implications | Readings must be rolled up to daily summaries and old data removed. Who checks this is unknown |
| Risks | Too short for an annual review. Too long raises cost and data exposure |
| Alternatives | 24 months of outages. 7 days of detailed readings. Decide after the architect's sizing |
| Domain check | Yes. What industrial customers expect to be able to look back at is unknown |
| Founder decision | Recorded in section 10 and the register (D-03) |

### OQ-04 Which notification channel?

| Field | Content |
| --- | --- |
| Where it appears | FR-OUT-05 (Could) |
| Decision type | Business. The provider choice belongs to the architect |
| Current proposal | Email first, text later |
| Recommendation | Email first, text later. Low urgency, because notifications are Could |
| Reasoning | Email needs no extra provider. Contact details must be simulated (FR-OUT-05, NFR-PRV-01). A fallback contact message exists (FR-SUP-06) |
| Business impact | Email may be read late during an outage, which weakens G-01 for the notification path |
| Operational implications | Someone maintains simulated contact lists. Opt-in and opt-out policy is unknown |
| Risks | Delayed or missed notice. Contact data is still personal data in kind, even when simulated |
| Alternatives | Text first. Both. In-app only with no push |
| Domain check | No. Preferred channels for industrial operators are unknown |
| Founder decision | Recorded in section 10 and the register (D-04) |

### OQ-05 What may a grid partner see?

| Field | Content |
| --- | --- |
| Where it appears | FR-API-01 to FR-API-03 (Could), partner key row in the data table |
| Decision type | Business. Key handling goes to the security review |
| Current proposal | Plant-level output and unplanned outage status of plant units only. No customer-level data |
| Recommendation | If a partner API is built, keep exactly that scope. Separately decide whether to build it in version 1 at all (D-28) |
| Reasoning | Minimal disclosure. No real partner is identified, so what any partner needs is unknown |
| Business impact | None for customers. Partner relationships are unknown |
| Operational implications | Keys are created and revoked by the platform admin (FR-API-02). Who agrees data terms with a partner is unknown |
| Risks | Sharing without an agreement. Plant output may be commercially sensitive (unknown). Key leakage |
| Alternatives | No partner API in version 1. Add planned outages. Aggregated figures only |
| Domain check | Yes. What partners need and what sharing is acceptable is unknown |
| Founder decision | Recorded in section 10 and the register (D-05) |

### OQ-06 What monthly AWS spending limit and chatbot limit per user?

| Field | Content |
| --- | --- |
| Where it appears | NFR-CST-01, NFR-AI-01, C-04, G-06 |
| Decision type | Business. Only you can answer |
| Current proposal | Founder decides. A low monthly limit with an alarm at 80% |
| Recommendation | Set a monthly ceiling you can afford to lose, before the architect designs anything. The amount is unknown, so this pack proposes no figure. Set the chatbot limit only when the chatbot is scheduled |
| Reasoning | G-06 says "spend within the limit" but no limit exists, so G-06 cannot be measured. Cost drivers are named in the growth notes (more supply points, more chatbot use) |
| Business impact | The ceiling caps scope and the number of environments (NFR-ENV-01) |
| Operational implications | Someone watches the alarm and tears down environments between sessions (P-06, NFR-MNT-01). With one builder (C-04), that is you |
| Risks | Runaway cost from forgotten resources or AI usage. An alarm without a number means nothing |
| Alternatives | Alerts with no hard cap |
| Domain check | No. The architect should cost the A6 sizes against your ceiling |
| Founder decision | Recorded in section 10 and the register (D-06) |

### OQ-07 What kind of businesses are the customers?

| Field | Content |
| --- | --- |
| Where it appears | A4, advisor answers table |
| Decision type | Business. These are fictional companies you define |
| Current proposal | Customer A: continuous-process manufacturer. Customer B: cold storage and distribution |
| Recommendation | Accept the contrasting profiles as fictional personas, or choose your own. No requirement ID depends on them |
| Reasoning | Contrasting sensitivities to short interruptions versus long ones give richer test scenarios and persona stories |
| Business impact | Shapes personas, user stories and a future scenario library, none of which exist yet |
| Operational implications | None |
| Risks | The sensitivities described (A sensitive to short interruptions, B to duration) are unvalidated characterisations. If wrong, scenarios are unrealistic but harmless |
| Alternatives | Keep customers generic ("industrial customer"). Founder-defined types |
| Domain check | Yes, but low stakes |
| Founder decision | Recorded in section 10 and the register (D-07) |

### OQ-08 Are the availability and recovery targets acceptable?

| Field | Content |
| --- | --- |
| Where it appears | NFR-AVL-01, NFR-REL-01 |
| Decision type | Mixed. You accept the target. The architect says what it costs |
| Current proposal | 99.5% a month and 99.9% during declared outages. Restore within 4 hours. No more than 24 hours of data lost |
| Recommendation | Accept 99.5%, 4 hours and 24 hours as practice targets, stated as targets and not commitments. Hold the 99.9% during outages until the architect has costed it |
| Reasoning | The architect noted (R-08) that 99.5% allows about 3.6 hours of downtime a month, which could fall during an outage. The higher target is the one most tied to value, but it conflicts with C-04 (limited budget), OQ-06 and the cost of extra environments |
| Business impact | Sets what customers could rely on in this fictional world |
| Operational implications | Uptime monitoring and a quarterly restore test (NFR-REL-01). Out-of-hours response by one builder is unknown |
| Risks | A promise you cannot keep. Unplanned cost |
| Alternatives | One target of 99.5%. No availability target for version 1, relying only on the fail-safe Unknown status (FR-SUP-04) |
| Domain check | Yes. What availability an outage-status service needs is unknown |
| Founder decision | Recorded in section 10 and the register (D-08) |

### OQ-09 Is the baseline right?

| Field | Content |
| --- | --- |
| Where it appears | Baseline and target table |
| Decision type | Business. You own this fictional company's starting point |
| Current proposal | Five assumed rows: customers learn of outages by phone or equipment trips, no single view of supply, informal restoration information, ad hoc planned outage notice, notes and calls for records |
| Recommendation | Confirm or rewrite each of the five rows. If unsure, label the baseline illustrative and do not use it to justify features |
| Reasoning | Each target row maps to a requirement (status feed to FR-SUP-01, ETR to FR-OUT-08, notice to FR-OUT-09, audit to FR-AUD-01). The baseline is what justifies them, and it is currently an AI assumption |
| Business impact | It explains why the product exists |
| Operational implications | None |
| Risks | Features justified by a problem nobody confirmed |
| Alternatives | Skip the baseline for a fictional learning project (the architect flagged this as a gap in R-10) |
| Domain check | Yes. How plausible the baseline is, is unvalidated |
| Founder decision | Recorded in section 10 and the register (D-09) |

### OQ-10 What lead time for planned outage notice?

| Field | Content |
| --- | --- |
| Where it appears | FR-OUT-09, advisor finding A-11 |
| Decision type | Business policy for the fictional company |
| Current proposal | 7 days |
| Recommendation | Do not treat 7 days as a requirement yet. It has no source: A-11 says "proposed, open for the founder", and the web source cited says to notify early but gives no number as far as this pack has read |
| Reasoning | A number with no basis becomes false precision |
| Business impact | Sets how much warning customers get |
| Operational implications | Planned work must be known 7 days ahead. How urgent work, which cannot give 7 days, is communicated is undefined (unknown) |
| Risks | An unrealistic lead time. Urgent maintenance (FR-OPS-02 priority "urgent") cannot meet it |
| Alternatives | 48 hours. 14 days. Set per customer. No planned notice in version 1 |
| Domain check | Yes. Required before this becomes a requirement |
| Founder decision | Recorded in section 10 and the register (D-10) |

## 4. Decision register

Legend. **Type:** Business means you decide. Mixed means you set the policy and the architect or security engineer designs it. **Domain check** means a qualified validation is still needed. Every decision is **Pending**. D-01 to D-10 are OQ-01 to OQ-10, with details in section 3.

| ID | Decision description | Current proposal | Recommended option | Alternatives | Reasoning | Business impact | Risks | Founder decision |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| D-01 | **Mixed.** Operator front door (OQ-01; FR-ACC-08) | Admin portal | Confirm admin portal for all staff | Public website with staff features | FR-ACC-08 already requires it | No extra surface | High-value target, operator lock-out | Founder, 2026-12-05: admin portal access is by privilege (RBAC), not blanket for all staff |
| D-02 | **Business.** Who may use the chatbot (OQ-02; FR-BOT-*) | Staff only, Later | Staff only, when built | Customers too. Drop it | Internal safety documents. Fewer exposure paths | No customer AI. No v1 staff user for it | Over-trust, prompt injection | Delegated to product owner, 2026-12-05: staff only |
| D-03 | **Business. Domain check.** History length (OQ-03; FR-SUP-03, FR-OUT-04) | 12 months outages, 30 days readings | Keep as placeholder, revisit after architect cost view | 24 months. 7 days detail | No customer evidence | What customers can review | Too short or too costly | Delegated to product owner, 2026-12-05: keep 12 months and 30 days as placeholder |
| D-04 | **Business.** Notification channel (OQ-04; FR-OUT-05) | Email first | Email first, text later | Text first. Both. In-app only | No provider needed. Could priority | Late reading in an outage | Missed notice | Delegated to product owner, 2026-12-05: email first, text later |
| D-05 | **Business. Domain check.** Partner data scope (OQ-05; FR-API-*) | Plant-level only | If built, plant-level only, no customer data | Add planned outages. Aggregates only | Minimal disclosure. Partner unknown | None for customers | Unagreed sharing, key leakage | Delegated to product owner, 2026-12-05: plant-level only, if a partner API is built |
| D-06 | **Business.** Spending ceiling (OQ-06; NFR-CST-01, NFR-AI-01) | Low limit, alarm at 80% | You set a ceiling first. Amount unknown | Alerts with no cap | G-06 unmeasurable without a number | Caps scope and environments | Runaway cost | Founder, 2026-12-05: choose a limit and set an alarm. Chosen: see section 10 |
| D-07 | **Business. Domain check.** Customer profiles (OQ-07; A4) | A manufacturer, B cold storage | Accept as fictional personas | Generic. Founder-defined | Contrast enriches scenarios. No requirement depends on it | Shapes personas | Unvalidated traits | Delegated to product owner, 2026-12-05: accept as fictional personas |
| D-08 | **Mixed. Domain check.** Availability and recovery targets (OQ-08; NFR-AVL-01, NFR-REL-01) | 99.5%, 99.9% in outages, 4h, 24h | Accept 99.5%, 4h, 24h as targets. Hold 99.9% until costed | Single 99.5%. None | 99.9% conflicts with C-04 and cost | What customers could rely on | Unkeepable promise | Delegated to product owner, 2026-12-05: accept 99.5%, 4h, 24h. Hold 99.9% until costed |
| D-09 | **Business. Domain check.** Baseline (OQ-09; baseline table) | Five assumed rows | You confirm or rewrite | Mark illustrative. Skip | Baseline justifies features | Why the product exists | Invented problem | Delegated to product owner, 2026-12-05: label baseline illustrative, do not use it to justify features |
| D-10 | **Business. Domain check.** Planned outage notice lead time (OQ-10; FR-OUT-09) | 7 days | Treat as placeholder with no source | 48 hours. 14 days. Per customer. None | No basis for 7 days | Customer planning | Urgent work cannot comply | Delegated to product owner, 2026-12-05: 7 days stays a placeholder |
| D-11 | **Business.** Version 1 role set (A1) | Four roles | Accept four, but decide explicitly on maintenance engineer and shift supervisor | Add shift supervisor (FR-OUT-06). Add maintenance engineer | Smallest set covering both front doors and cross-organisation staff | Later roles unavailable. Maintenance from your sketch absent | Later roles may force redesign (R-09) | Founder, 2026-12-05: add maintenance engineer and shift supervisor to version 1 |
| D-12 | **Business.** Customer value order (A2) | Status and outages first, history Should, notifications Could | Accept | Notifications Should | Matches G-01. No customer research exists | Sets build order | Wrong priority | Delegated to product owner, 2026-12-05: accept |
| D-13 | **Mixed. Domain check.** Outage visibility target (A3; NFR-TIM-01; G-01) | 5 minutes for 99% of events | Accept as a simulation target with the defined clock | 1 minute. 15 minutes | Now measurable (R-08). The 5 minutes has no source | Drives real-time cost | Constrains architecture | Delegated to product owner, 2026-12-05: accept as simulation target |
| D-14 | **Business.** Domain validation stance (A5) | AI advisor's general practice | State that domain content is simulation realism only. Validate flagged items if realism matters | Hire or consult a qualified engineer. Accept unvalidated | The advisor is an AI role. An outside AI advisor is also unvalidated | Credibility of the simulation | False confidence | Founder, 2026-12-05: the advisor with experience validates (an AI advisor, see section 10) |
| D-15 | **Mixed. Domain check.** Simulation sizes (A6; NFR-SCL-01, NFR-PER-01) | 2 organisations, 3 sites, 2 supply points, 4 units, about 484,000 readings a day | Accept as starting values for the architect to cost | Smaller (1 site each) | Arbitrary but needed to cost | Cost and test realism | Too small hides problems | Delegated to product owner, 2026-12-05: accept as starting values |
| D-16 | **Mixed.** Principles P-01 to P-08 | All proposed | Approve P-01 to P-05 and P-08. Architect confirms P-06 and P-07. Security checks P-01 to P-03 | Amend. Drop | P-06 and P-07 are technical | Sets design direction | P-07 may restrict options | Delegated to product owner, 2026-12-05: approve P-01 to P-05 and P-08. Architect confirms P-06, P-07 |
| D-17 | **Business.** Goals G-01 to G-06 | All proposed | Approve with edits: G-06 needs the D-06 number | Rewrite | Goals trace every FR | Defines success | Unmeasurable G-06 | Delegated to product owner, 2026-12-05: approve. G-06 uses the D-06 limit |
| D-18 | **Business.** Constraints C-01 to C-06 | All proposed | Confirm. C-01 reflects your statement that AWS is used. C-04 needs D-06 | Amend | Others were proposed by Claude | Fixes the boundaries | Hidden assumption | Delegated to product owner, 2026-12-05: confirm C-01 to C-06 |
| D-19 | **Business.** Headline success measure | Outage-time accuracy (company story) and G-06 | Headline on project outcomes: isolation tests pass, findings fixed, environment rebuilt. Keep outage timing as a G-01 target | Keep both. One number | Real-world accuracy cannot be measured on simulated data, but time-to-visible can be tested | Defines "done" | Vague success | Delegated to product owner, 2026-12-05: headline on project outcomes, keep outage timing as G-01 target |
| D-20 | **Business. Domain check.** Status vocabulary (FR-SUP-01) | Energised, Degraded, De-energised, Planned outage, Unknown | Accept for simulation. "Degraded" needs a definition (unknown) | Three states | A-06 | Customer clarity | Undefined Degraded | Delegated to product owner, 2026-12-05: accept. Degraded definition still owed |
| D-21 | **Business. Domain check.** Automatic customer notice before operator confirms (FR-SUP-05) | Show "possible supply issue" automatically | Decide explicitly. Accept for version 1 only with founder-approved wording and a plan for false alarms | Operator-confirmed only. Staff-only alert first | Speed against false alarms (A-05). Thresholds do not exist yet | Customer trust | False alarms | Founder, 2026-12-05: staff see the possible issue first, then customers are allowed to see it. Reading to confirm, section 10 |
| D-22 | **Business. Domain check.** Control of "Restored" (FR-OUT-07, FR-OUT-06) | Telemetry plus operator in v1. Supervisor sign-off Later | Keep telemetry plus operator. Decide whether four-eyes sign-off is pulled into v1 | Pull shift supervisor into v1 | A-04 argues safety relevance, unvalidated | Trust in "Restored" | Wrong "Restored" | Founder, 2026-12-05: yes, a second sign-off for Restored |
| D-23 | **Business. Domain check.** Outage update commitments (FR-OUT-08) | Range estimate, update every 30 minutes | Accept the range principle. Treat 30 minutes as a placeholder | No cadence. 15 or 60 minutes | Staffing is unknown | Customer expectations | Cannot keep cadence | Delegated to product owner, 2026-12-05: range principle yes, 30 minutes placeholder |
| D-24 | **Mixed. Domain check.** Stale-data threshold (FR-SUP-04, NFR-TIM-02) | 2 minutes | Confirm the principle (never show Energised on stale data). Set the number after validation and architect sizing | 1 or 5 minutes | No source for 2 minutes | False Unknown against missed staleness | Wrong threshold | Delegated to product owner, 2026-12-05: principle yes, 2 minutes placeholder |
| D-25 | **Mixed.** Admin visibility against simulator controls (FR-ACC-09 against FR-DAT-03) | Contradictory | Principle: platform admin never sees operational data. Simulator controls are a separate test-environment capability | Admin gets both. A separate test role | Removes the conflict | Clear separation of duties | Test role misuse | Founder, 2026-12-05: simulator controls go to the operations team only |
| D-26 | **Mixed. Domain check.** Staff access across organisations (FR-TEN-05, roles table) | Operator sees all supply points. Admin none | Confirm whole-system view for the operator, with every use logged and per-role data lists written later | Operator acts per organisation | A-08's claim of whole-system need is unvalidated | Operational workable | Cross-tenant exposure | Delegated to product owner, 2026-12-05: operator sees all supply points, every use logged |
| D-27 | **Business.** Chatbot in version 1? (E9; G-06) | Later, all 7 items | Keep out of the first release but give it a named milestone right after isolation is proven | Minimal read-only chatbot in v1. Never | Project purpose is AI security | AI learning delayed or lost | Goal unmet if never built | Founder, 2026-12-05: chatbot is in version 1 |
| D-28 | **Business.** Partner API in version 1? (FR-API-01 to -03) | Could, labelled v1 in backlog | Defer unless you want API-key practice | Keep as Could | Low value, extra exposure | Minor | Scope creep | Delegated to product owner, 2026-12-05: defer partner API out of version 1 |
| D-29 | **Mixed.** Environments and cost (NFR-ENV-01 against C-04, OQ-06) | Dev, test, production separate | Confirm test must be separate from production because attack testing happens there. Number of environments after D-06 | One non-production environment with teardown | Attack tests must not touch production | Cost | Overspend | Delegated to product owner, 2026-12-05: separate test environment. Count after cost |
| D-30 | **Business.** Retention and offboarding (NFR-AUD-01, FR-TEN-06) | Audit kept 1 year. Data removed "on request" with no timeline | You set audit retention and a removal timeline. Both unknown | Defer until sizing | No regulation claimed (C-05) | Storage and privacy posture | Undefined removal | Delegated to product owner, 2026-12-05: audit 1 year. Removal within 30 days of request, placeholder |
| D-31 | **Business.** Definition of version 1 | Backlog labels six Could items v1 | Decide which Could items are v1 commitments. Timeline unknown | All in. None | Requirements say Could means "if time allows" | Scope and time | Scope creep | Delegated to product owner, 2026-12-05: Must and Should are version 1. Could is if time allows |
| D-32 | **Business.** Commercial and service commitments | Not in the repo | Record that no pricing, contract or SLA is modelled in v1 and that targets are not SLAs | Define fictional pricing and SLA | The company story, outside the repo, lists pricing as open. Requirements are silent | Avoids implied promises | Unclear obligations | Delegated to product owner, 2026-12-05: targets are not SLAs. No pricing modelled in version 1 |
| D-33 | **Business.** Control room staffing and customer-communication ownership (FR-OUT-02, -08, -09, FR-SUP-06) | Not defined | Decide who writes and approves customer-facing outage text and whether round-the-clock cover is assumed. Both unknown | Operator drafts, supervisor approves (Later) | Updates need an author | Customer experience | Unowned updates | Delegated to product owner, 2026-12-05: operator drafts customer text, shift supervisor approves. No round-the-clock cover assumed |

## 5. Unresolved architect findings

### 5.1 Status of all 16 findings in requirements v0.2

| ID | Topic | Status | Evidence in v0.2 |
| --- | --- | --- | --- |
| R-01 | No source | Partially addressed | Source column on FR rows, stakeholders, goals |
| R-02 | Status determination | Partially addressed | FR-SUP-05, FR-OUT-01 |
| R-03 | Data requirements | Partially addressed | Data requirements section, sizes, retention periods |
| R-04 | Staff across organisations | Addressed | FR-TEN-05, FR-ACC-09, roles table |
| R-05 | Reading ownership | Addressed | FR-DAT-02, data entity table |
| R-06 | FR-TEN-02 untestable | Addressed | FR-TEN-02 to FR-TEN-04 |
| R-07 | Sizing | Partially addressed | A6, NFR-SCL-01, NFR-PER-01 (assumed values) |
| R-08 | Measurement points | Addressed | NFR-TIM-01, NFR-AVL-01 |
| R-09 | Approval states | Partially addressed | FR-OUT-02 states, FR-OPS-04 states |
| R-10 | Baseline and target | Partially addressed | Baseline and target table (assumed) |
| R-11 | Integration and environments | Partially addressed | NFR-ENV-01 only |
| R-12 | Simulator controls | Addressed | FR-DAT-03 |
| R-13 | Wording | Addressed | FR-ACC-02, FR-ACC-08, FR-OUT-05, "Platform admin" |
| R-14 | Tenant lifecycle | Partially addressed | FR-ACC-05, FR-TEN-06 |
| R-15 | Regulatory position | Addressed | C-05 |
| R-16 | Change log | Addressed | Change log in requirements.md |

**Totals:** 8 addressed, 8 partially addressed, 0 unresolved.

### 5.2 What remains open

| ID | What remains | Who resolves | Link |
| --- | --- | --- | --- |
| R-01 | NFR table has no Source column. The backlog assigned NFR goals by script, unconfirmed. Stakeholder concerns are not linked to requirements. No user stories | Product owner | D-17 |
| R-02 | FR-SUP-05 says "documented thresholds", which do not exist. Cause categories in FR-OUT-01 are undefined | Founder, domain validation, architect | D-20, D-21 |
| R-03 | No data owner column. Classification is only proposed. Entities for Later features are open. "Plant network element" detail is open | Architect, product owner | D-30 |
| R-07 | Sizes are assumptions with no basis. Users per organisation and concurrency are unvalidated | Founder, architect | D-15 |
| R-09 | Who approves a procedure is undefined (FR-OPS-04 says the safety officer "manages" them). Ticket approval states (FR-BOT-02) are not designed. Supervisor sign-off is Later | Product owner, security | D-22 |
| R-10 | The baseline is assumed | Founder | D-09 |
| R-11 | Notification provider, partner API format and versioning, and sign-in integration are not captured | Architect | Section 9 |
| R-14 | No timeline for removing an organisation's data, and no data export | Founder, architect | D-30 |

**Also:** requirements line 16 says the architect's findings were "applied". Eight are only partly addressed, so that wording should be corrected when the product owner next revises the file.

## 6. Unresolved domain findings

### 6.1 Status of all 15 advisor findings in requirements v0.2

| ID | Topic | Status | Evidence | Residual |
| --- | --- | --- | --- | --- |
| A-01 | Supply points, shared network | Addressed | FR-DAT-02, FR-SUP-01, data table | Topology realism unvalidated |
| A-02 | Informational only | Addressed | P-08, FR-DAT-04, NFR-SAF-01 | "Fallback procedure exists" has no content |
| A-03 | Fail-safe Unknown | Addressed | FR-SUP-04, FR-OPS-01 | 2-minute threshold unvalidated |
| A-04 | Outage lifecycle | Addressed | FR-OUT-01, -02, -07, -08 | Cause categories undefined. Cadence and safety claim unvalidated |
| A-05 | Status automatic and operator | Partially addressed | FR-SUP-05 | Thresholds do not exist. Founder decision pending (D-21) |
| A-06 | Status vocabulary, momentary interruptions | Partially addressed | FR-SUP-01 five statuses | No requirement mentions momentary interruptions, and the sustained or momentary boundary is not defined |
| A-07 | Reliability reporting | Addressed | FR-OPS-07 (Could) | Whether it becomes a success measure is undecided |
| A-08 | Staff visibility | Addressed | FR-TEN-05, FR-ACC-09, roles | Conflicts with FR-DAT-03 (X-02). Whole-system claim unvalidated |
| A-09 | Chatbot and controlled procedures | Addressed | FR-OPS-04, FR-BOT-01, FR-BOT-05 | Approver undefined |
| A-10 | Maintenance jobs | Addressed | FR-OPS-02, FR-BOT-02 | Permit-to-work explicitly out of scope |
| A-11 | Planned outage notice | Addressed | FR-OUT-09 | Lead time open (D-10) |
| A-12 | Fallback contact | Addressed | FR-SUP-06 | Contact content unknown |
| A-13 | Time handling | Addressed | FR-DAT-05 | None |
| A-14 | Sizing | Partially addressed | A6, NFR-SCL-01 | Assumptions only (D-15) |
| A-15 | Answers to open questions | Unresolved | Proposals in requirements and advisor review | None accepted by the founder (D-01 to D-10) |

**Totals:** 11 addressed, 3 partially addressed, 1 unresolved.

### 6.2 What the advisor's own text leaves open

- A-06's recommendation to "record momentary interruptions separately" was not turned into a requirement.
- A-05 claims the cost of false alarms "a wording change handles". No evidence supports this.
- A-10's permit-to-work practice is excluded from scope by FR-OPS-02, which is reasonable, but nothing says what the platform does when work needs a permit.

### 6.3 Domain validation register

No item below has been validated by a qualified person. The advisor used general web sources for principles (reliability reporting, industrial security zones, outage communication). They do not establish any specific number below for a plant of this kind.

| # | Item | Where | Claim or number | What validation is needed |
| --- | --- | --- | --- | --- |
| 1 | Supply chain model | Data requirements, advisor review | Generators feed a shared network. Customers connect at supply points | Confirm the simplified topology is acceptable as a fictional model |
| 2 | Status vocabulary | FR-SUP-01 | Five statuses | Confirm the terms and define "Degraded" |
| 3 | Suspected-status thresholds | FR-SUP-05 | "Documented thresholds" | They do not exist. Need defining |
| 4 | Stale data | FR-SUP-04, NFR-TIM-02 | 2 minutes | Confirm or replace |
| 5 | Restoration rule | FR-OUT-07, A-04 | Restored only when telemetry confirms and an operator acts. Claim that customers may restart equipment | Confirm the rule and the claim |
| 6 | Outage causes | FR-OUT-01 | Cause categories | List does not exist |
| 7 | Estimate and updates | FR-OUT-08 | Range with confidence, update every 30 minutes | Confirm cadence and staffing assumption |
| 8 | Planned notice | FR-OUT-09 | 7 days | No source |
| 9 | Sustained and momentary | A-06 | Interruptions over 5 minutes are sustained | One general source. Applicability unchecked |
| 10 | Reliability measures | FR-OPS-07 | SAIFI, SAIDI, CAIDI style | Confirm the measures suit a plant-side platform |
| 11 | Maintenance classes | FR-OPS-02 | Priorities safety-critical, urgent, routine | Confirm class names |
| 12 | Control room view | A-08, FR-TEN-05 | Whole-system view needed | Confirm |
| 13 | Simulation sizes | A6 | Interval 10 seconds, 8 measurements per unit, user counts | Confirm plausibility |
| 14 | Availability | NFR-AVL-01 | 99.5%, 99.9% in outages | Confirm what a status service needs |
| 15 | Customer profiles | A4 | A and B sensitivities | Confirm |
| 16 | Procedure control | FR-OPS-04 | Owner, version, approval date, review date, states | Confirm attributes |

## 7. Missing business decisions

### 7.1 Decisions nobody has made

| # | Missing decision | Why it matters | Known today | Link |
| --- | --- | --- | --- | --- |
| M-01 | Commercial model, pricing, contracts | Shapes obligations and priorities | Unknown. Requirements are silent. The company story outside the repo lists pricing as open | D-32 |
| M-02 | Service commitments and liability for wrong status | NFR targets could be read as promises | Targets are labelled proposals. Nothing says they are not SLAs | D-32 |
| M-03 | Control room staffing and ownership of customer text | FR-OUT-02, -08 and -09 need an author | Unknown | D-33 |
| M-04 | What "done" means for this learning project, and the timeline | G-06 is vague. No dates exist | Timeline unknown | D-19, D-31 |
| M-05 | The budget number | G-06, NFR-CST-01 cannot be measured | Unknown | D-06 |
| M-06 | Retention and deletion timelines | FR-TEN-06, NFR-AUD-01 | 1 year audit only | D-30 |
| M-07 | Customer support and escalation content | FR-SUP-06 shows contact details, but nothing says whose | Unknown | D-33 |
| M-08 | Evidence of what the fictional customers need | A2, OQ-03, OQ-04 rest on assumption | None recorded | D-12 |
| M-09 | Who validates domain content | Everything in 6.3 | Unknown | D-14 |

### 7.2 Contradictions

| ID | Contradiction | Where | Resolve with |
| --- | --- | --- | --- |
| X-01 | OQ-01 is open, but FR-ACC-08 (Must) already requires all staff on the admin portal | OQ-01, FR-ACC-08, roles table | D-01 |
| X-02 | The platform admin may not see operational data (FR-ACC-09) but runs simulator controls that create outages (FR-DAT-03) | FR-ACC-09, FR-DAT-03 | D-25 |
| X-03 | The project's purpose is AI security learning (G-06), yet E9 (7 items) is entirely Later, and the staff-only chatbot has no version 1 user | G-06, FR-BOT-*, OQ-02 | D-27 |
| X-04 | Your original sketch (see `docs/handoff/advisor-briefing.md`) had maintenance engineer, maintenance jobs and a file store. All are Later, so version 1 cannot test file isolation even though NFR-SEC-01's growth note says it applies to files | FR-OPS-02 to -04, NFR-SEC-01 | D-11 |
| X-05 | NFR-AVL-01 asks for 99.9% during outages while C-04, NFR-CST-01 and NFR-ENV-01 limit cost, and OQ-08 calls the targets acceptable "for a practice project" | NFR-AVL-01, C-04, OQ-08 | D-08 |
| X-06 | The backlog says it is generated from requirements.md, but its NFR goal links do not exist there | Backlog, NFR table | D-17 |
| X-07 | The backlog's open-question table lists 4 items. The requirement text names OQ-01 and OQ-02, which are missing from it, and five open questions are named nowhere | Backlog, requirements | Product owner |
| X-08 | Requirements say architect findings were "applied", but 8 of 16 are partial | Review chain, line 16 | Product owner |
| X-09 | The backlog labels 6 Could items for version 1, while the requirements define Could as "if time allows" | Backlog mapping, priority key | D-31 |

### 7.3 Assumptions presented as facts

| # | Statement | Where | Why it is an assumption |
| --- | --- | --- | --- |
| F-01 | "Generators feed a shared network. Customers connect at supply points." | Data requirements, advisor review | It is a simplified model for a fictional plant, stated as a fact |
| F-02 | "Customers may restart equipment when told power is back" | Advisor A-04 | Unvalidated reasoning |
| F-03 | "A control room must see the whole system to operate safely" | Advisor A-08 | Unvalidated |
| F-04 | Numbers without a "proposed" mark in their row: 2-minute stale limit, 30/15-minute session limits, lockout after 5 failures, 1-year audit retention, 99.9% in outages, WCAG 2.1 AA | FR-SUP-04, NFR-SEC-04, -05, NFR-AUD-01, NFR-AVL-01, NFR-ACC-01 | The file header says all numbers are proposals, but the rows read as settled and no source is recorded |
| F-05 | "Interruptions longer than 5 minutes count as sustained" | Advisor A-06 | Rests on one general source. Applicability unchecked |
| F-06 | False alarms are handled "by a wording change" | Advisor A-05 | No evidence |
| F-07 | "Recommendations applied" and "findings applied" | Review chain | Overstates the partial items |

## 8. Recommended decisions requiring founder attention

| When | Decisions | Why |
| --- | --- | --- |
| Decide first. They change scope or purpose | D-27 chatbot, D-11 version 1 roles, D-06 budget, D-14 domain validation | Everything else depends on scope, money and how far you trust the domain content |
| Before the architect starts diagrams | D-01 operator front door (or change FR-ACC-08), D-25 admin and simulator, D-26 staff access, D-21 automatic notice, D-22 Restored control, D-13 and D-08 targets | These change what the diagrams show |
| Quick confirmations | D-16 principles, D-17 goals, D-18 constraints, D-02, D-04, D-07, D-12, D-20 | Low risk, and mostly confirm what is already written |
| Can wait, but not forever | D-03, D-05, D-28, D-09, D-10, D-15, D-19, D-23, D-24, D-29, D-30, D-31, D-32, D-33 | Each needs either validation or the budget answer first |

## 9. Items that should be deferred to architecture or security review

These are not founder decisions. Where they appear in earlier documents as defaults, they are Claude's proposals.

| Item | Related IDs | To | Why it is not a founder decision |
| --- | --- | --- | --- |
| Technology defaults: language, infrastructure tool, region, database, identity service, API pattern. They are not in the four source documents. They appear in the Agent Build Instructions document and the advisor briefing | C-01, P-06, P-07 | Enterprise architect | Technical choices that must trace to approved requirements |
| Tenant isolation mechanism | FR-TEN-02 to -04, NFR-SEC-01, P-01 | Architect, security | Design |
| Audit log tamper-evidence | FR-AUD-01, NFR-AUD-01 | Security, architect | Design |
| Real-time versus polling design and time budget across steps | NFR-TIM-01, NFR-TIM-02 | Architect | Design |
| Notification provider | FR-OUT-05, R-11 | Architect | Technical |
| Partner API design, versioning and key handling | FR-API-01 to -03, R-11 | Architect, security | Technical |
| Sign-in method, MFA type, session limits, lockout | FR-ACC-03, NFR-SEC-04, -05 | Security | Security control design |
| Encryption and secrets handling | NFR-SEC-03, NFR-SEC-06 | Security | Security control design |
| Chatbot guardrails and prompt-injection defence | FR-BOT-*, NFR-SEC-07 | Security, architect | AI security design |
| Boundary between plant simulation and platform | FR-DAT-04, P-08, A-02 | Architect, security | Zone and flow design |
| Simulator kept out of production | FR-DAT-03, NFR-ENV-01 | Security | Control design |
| Environment layout | NFR-ENV-01 | Architect, after D-06 | Cost and design |
| Backup and restore mechanism | NFR-REL-01 | Architect | Design |
| Monitoring and alerts | NFR-OBS-01 | Architect, security | Design |
| Data model, classification review and retention mechanism | Data requirements, R-03 | Architect, security | Design |
| Threat model, risk register, security acceptance criteria, Jira design notes | All | Security | Security review |
| Diagram plan | R-11 | Architect | Design |

**Still owed by the product owner (not a deferral):** user stories and personas, fixing the NFR Source column, correcting the review chain wording, and adding the missing requirement for momentary interruptions or deciding to drop it.

## 10. Founder decisions recorded 2026-12-05

"Founder" means you decided. "Delegated" means you told me to decide, so I adopted my recommended option. Delegated choices that rest on a placeholder number stay open to change. `requirements.md` has not been changed yet. The product owner revises it to v0.3 with an impact assessment.

### 10.1 Your decisions and what they change

| ID | Decision | Effect on the requirements |
| --- | --- | --- |
| D-27 | Chatbot in version 1 | E9 (FR-BOT-01 to -05, NFR-SEC-07, NFR-AI-01) moves from Later to version 1. Settles X-03 |
| D-11 | Add maintenance engineer and shift supervisor | Version 1 has six roles. FR-OPS-02, FR-OPS-03 (jobs, inspection reports, so file storage and file isolation can be tested) and FR-OUT-06 move into version 1. Settles X-04. Updates A1 |
| D-22 | Second sign-off for Restored | FR-OUT-06 becomes a version 1 rule: the shift supervisor signs off Restored before customers see it. FR-OUT-07 still requires telemetry |
| D-21 | Staff see a possible issue first, then customers | FR-SUP-05 changes: the system no longer shows it to customers on its own. Because an operator now releases it, NFR-TIM-01 (5 minutes) must count the operator's time, so the target may need review |
| D-01, D-25 | Portal access by privilege. Simulator controls to the operations team only | FR-ACC-08 is reworded: staff sign in on the admin portal, and what each person sees depends on their role. FR-DAT-03 changes from "platform admin" to the operations team role. Settles X-01 and X-02 once that role is defined (OQ-11) |
| D-14 | The advisor with experience validates domain content | Domain items in 6.3 go to your ChatGPT advisor. That is still an AI, not a licensed engineer, so A5 stays: not for real-world use |
| D-06 | Limit chosen and alarm | See 10.2 |

### 10.2 Spending limit (D-06, delegated)

- **Monthly limit: USD 50** for the whole AWS account, as a placeholder. This is my judgement, not a costed figure. Once the architect has costed the starting sizes (A6), including the chatbot now in version 1, raise or keep it.
- **Alarms:** 50%, 80% and 100% of the limit, by email to you. This is NFR-CST-01 with the number filled in.
- **Chatbot limit per user:** 20 questions a day, a placeholder for NFR-AI-01.
- **Not done:** no alarm exists in AWS. I have no access to your account, and the build creates it. The alarm warns and does not stop spending, so the plan relies on tearing environments down when not in use.

### 10.3 New questions your decisions created

| ID | Question | My proposed default |
| --- | --- | --- |
| OQ-11 | "Operations team" is not in the role table. Who is it: the control room operator, or a new role? | A new version 1 role, "Operations engineer", for simulator controls in test environments only. It sees no customer data and is never in production |
| OQ-12 | The chatbot may answer only from approved procedures (FR-BOT-01), but the safety officer who manages them (FR-OPS-04) is still Later. Who approves procedures in version 1? | Pull FR-OPS-04 into version 1. The shift supervisor approves a small set of fictional procedures. The safety officer stays Later |
| OQ-13 | Confirm my reading of D-21: staff see the suspected issue, and an operator releases the customer notice (with wording you approve). Or did you mean customers see it automatically? Is a second sign-off needed on that release too? | Operator releases. No second sign-off on the release, only on Restored |

### 10.4 Consequences to know

- **Scope grew.** Version 1 goes from 4 roles to 6, and gains the chatbot, maintenance jobs and inspection reports. Cost, build time and the attack surface all rise. The architect must cost this against the USD 50 limit.
- **Contradictions X-01 to X-04 are settled in principle.** X-05 to X-09 are not.
- **Counts are out of date.** The 78 requirements and 36/22/6/14 split change when v0.3 moves items out of Later.
- **The security review is still not started.** Nothing here lets tickets or code begin.

### 10.5 Next steps

1. You answer OQ-11 to OQ-13 (or accept the defaults).
2. Product owner writes `requirements.md` v0.3 with the changes above and an impact assessment, then regenerates the backlog.
3. Enterprise architect costs the new scope against the limit.
4. AI security engineer reviews.

## 11. Decisions since 2026-12-05

Recorded 2026-12-06. IDs continue from D-33. All are founder decisions unless marked. None is Approved or Confirmed in `requirements.md`, which is not yet at v0.3.

| ID | Decision | Source | Effect on earlier items |
| --- | --- | --- | --- |
| D-34 | The project is a portfolio piece. The platform design uses EKS on Fargate, with Lambda only for event-driven work | Founder, 2026-12-06 | Replaces the Lambda-centred HLD drafted on 2026-12-06. P-07 now reads as managed services where they show sound design |
| D-35 | Design for production, deploy on demand. One architecture and one codebase. Profiles: production (documented, not run), demo, showcase, local. Security never differs between profiles | Founder, 2026-12-06 | Adds P-09 and P-10. NFR-ENV-01 and D-29 will be reworded in v0.3 to apply to the production design, with the demo as a recorded exception |
| D-36 | Infrastructure as code uses Terraform, with one settings file per profile over shared modules | Founder, 2026-12-06 | Replaces the unverified CDK default in the advisor briefing |
| D-37 | AWS region: us-east-1 (N. Virginia). The founder asked for the closest region and confirmed us-east-1 | Founder, 2026-12-06 | Settles the open region question. Availability of the chosen Bedrock model in us-east-1 is still to be checked |
| D-38 | In the demo profile, audit storage must be fully deletable at teardown. Audit logging stays on and application users still cannot edit or delete entries. Production keeps tamper-resistant storage | Founder, 2026-12-06 | The one recorded exception to P-03, FR-AUD-01 and P-10. Risk accepted: lower tamper-evidence for a few hours of simulated data |
| D-39 | The plant simulator runs as pods on a small EKS Fargate cluster in the plant-side account. ECS is not used anywhere | Founder, 2026-12-06 | Replaces the "Fargate task" label in the HLD and accounts diagrams |
| D-40 | The chatbot stays in version 1 and in the full design, as decided in D-27. Build order within version 1 is unchanged | Founder, 2026-12-06 | None |
| D-41 | Spending: the USD 50 monthly placeholder (D-06) is replaced by a per-demonstration limit and a budget alert. Production is not run, so it incurs no spend. The founder asked for an average estimate (section 11.1) and has not set a limit | Founder, 2026-12-06 (intent). Limit not set | Rewords D-06, NFR-CST-01 and C-04 in v0.3 |

### 11.1 Average cost estimate for the demo profile

This is an estimate for planning, not a quote. Rates are AWS list prices for us-east-1. Pod sizes and the running time are my assumptions.

| Item | Basis | Per hour running | Verified |
| --- | --- | --- | --- |
| EKS control plane, 2 clusters (main and plant side) | USD 0.10 per cluster per hour | 0.20 | Yes, AWS EKS pricing |
| Fargate pods, about 14 at 0.5 vCPU and 1 GB | USD 0.04048 per vCPU-hour and USD 0.004445 per GB-hour | 0.35 | Yes, AWS Fargate pricing |
| Aurora Serverless v2 at the minimum of 0.5 ACU | About USD 0.12 per ACU-hour | 0.06 | Partly. Figure from an AWS re:Post answer citing January 2024. Confirm |
| WAF, 1 web ACL and about 6 rules | USD 5 per ACL and USD 1 per rule per month, prorated hourly | 0.02 | Yes, AWS WAF pricing |
| Load balancer, VPC endpoints, Kinesis stream, GuardDuty, Inspector, Config, managed Prometheus and Grafana, CloudWatch, Bedrock use | Not yet priced | About 0.40 (allowance) | No |
| Total | | About 1.00 (range 0.70 to 1.50) | |

| Scenario | Estimate |
| --- | --- |
| One 4-hour demonstration, including set-up and the smoke test | About USD 4 (range 3 to 6) |
| Four demonstrations in a month | About USD 16 (range 12 to 24) |
| Showcase (static site and recorded walkthrough, always on) | Expected to be under USD 1 a month. Not yet priced |
| Local | Free |
| Stack left running by mistake | About USD 24 a day, so teardown and the alert matter |

Proposed alerts, for you to approve: a budget alert at USD 8 for each demonstration run and at USD 25 for the month. A new AWS account may hold promotional credits. I have not checked yours.
