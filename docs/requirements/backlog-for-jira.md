# TTPowerPlant: requirements backlog for Jira

**Status:** DRAFT, gated. Generated from `docs/requirements/requirements.md` v0.2. All items are Proposed.
**Change history:** 2026-12-06, principles P-09 and P-10 added from requirements v0.2.1. No other item changed.

TTPower is a fictional energy and utilities company. Its plant, customers and all data are fictional or simulated.

## Instructions for Claude Code (read first)

**Gate: do not create any Jira ticket and do not write application code yet.** The AI security engineer has not reviewed the requirements. The project rule is that tickets come only after the security design is approved. Until then, do only the safe tasks below.

**Safe tasks now**

1. Save this file as `docs/requirements/backlog-for-jira.md`. Do not edit requirement text. `docs/requirements/requirements.md` is the source of truth. If it changes, regenerate this file instead of editing by hand.
2. Check that every requirement ID in `requirements.md` appears exactly once here. The count table below says 52 functional and 26 non-functional items.
3. Optionally draft a Jira import file at `docs/requirements/jira-import-DRAFT.csv` for review only. Do not import it.

**After the gate passes** (the AI security engineer marks the design review PASSED in `docs/security/signoff.md`)

1. The AI security engineer adds security acceptance criteria to each item, including at least one test that must fail, and adds items to epic E11.
2. The product owner confirms priorities, and the founder moves items from Proposed to Confirmed.
3. Then import into Jira: one Epic per epic ID, a Story for each functional item and a Task for each non-functional item.

**Jira field mapping**

| Jira field | Value |
| --- | --- |
| Epic | Epic ID and name, for example E1 Identity and access |
| Issue type | Story for functional, Task for non-functional |
| Summary | Requirement ID followed by the first sentence of the requirement |
| Description | Requirement, acceptance check, goals, and a link to this file |
| Priority | Must is High, Should is Medium, Could is Low, Later is Lowest |
| Fix version | v1 for Must, Should and Could. Later for Later |
| Labels | Requirement ID, goal IDs, security-review-pending, fictional-simulated |

**Rules**

- Never put secrets, tokens or real data in the repo or in tickets. Do not commit Jira API tokens.
- Ask before anything that spends money, changes IAM permissions or deletes data.
- User stories and personas are not written yet. Stories will be added later and linked to these IDs.
- Nothing here is Confirmed. Every item is Proposed until the founder approves it.

## Counts

| Epic | Items | Must | Should | Could | Later |
| --- | --- | --- | --- | --- | --- |
| E1 Identity and access | 11 | 7 | 4 | 0 | 0 |
| E2 Tenant isolation | 8 | 7 | 1 | 0 | 0 |
| E3 Audit and observability | 5 | 3 | 1 | 0 | 1 |
| E4 Supply status | 7 | 3 | 4 | 0 | 0 |
| E5 Outage management | 10 | 5 | 3 | 1 | 1 |
| E6 Plant operations (admin portal) | 7 | 1 | 0 | 1 | 5 |
| E7 Simulation and data | 8 | 5 | 3 | 0 | 0 |
| E8 Partner API | 3 | 0 | 0 | 3 | 0 |
| E9 AI chatbot | 7 | 0 | 0 | 0 | 7 |
| E10 Cloud foundation and platform quality | 12 | 5 | 6 | 1 | 0 |
| E11 Security testing | 0 | 0 | 0 | 0 | 0 |
| **Total** | **78** | **36** | **22** | **6** | **14** |

Functional: 52. Non-functional: 26.

## Epics

| Epic | Name | Purpose |
| --- | --- | --- |
| E1 | Identity and access | Sign-in, roles, multi-factor authentication and account management for customers and staff. |
| E2 | Tenant isolation | One customer never sees another customer's data. Platform-wide staff access is controlled and logged. |
| E3 | Audit and observability | Tamper-evident audit log, alerts, and logs free of secrets and personal data. |
| E4 | Supply status | Status per supply point, fail-safe Unknown for stale data, history and fallback contact. |
| E5 | Outage management | Outage lifecycle, safe restoration, estimated restoration, notifications and planned outage notice. |
| E6 | Plant operations (admin portal) | Telemetry views, maintenance jobs, controlled safety procedures, reports and reliability reporting. |
| E7 | Simulation and data | Simulated telemetry, data model, simulator controls, no control path to plant equipment, sizing and safety. |
| E8 | Partner API | Read-only plant-level data for grid partners. |
| E9 | AI chatbot | Procedure assistant with strict limits. Later. |
| E10 | Cloud foundation and platform quality | Environments, cost control, performance, availability, backups, encryption, secrets, testing, usability and accessibility. |
| E11 | Security testing | Created by the AI security engineer: scans, attack tests in the test environment, findings. No items yet. |

## Suggested build order (Proposed)

1. E10 Cloud foundation, with the budget alarm and separate environments first
2. E7 Simulation and data
3. E2 Tenant isolation and E1 Identity and access
4. E3 Audit and observability
5. E4 Supply status, then E5 Outage management
6. E6 Plant operations (admin portal)
7. E8 Partner API and E9 AI chatbot (Later)
8. E11 Security testing runs throughout, in the test environment only

Each phase starts only after the security gate for that phase passes.

## Backlog by epic

Every item below has its security acceptance criteria **PENDING security review**. Non-functional goals were assigned when this file was generated and need confirming.

### E1 Identity and access

Sign-in, roles, multi-factor authentication and account management for customers and staff.

| ID | Type | Requirement | Role | Priority | Release | Goals | Acceptance check |
| --- | --- | --- | --- | --- | --- | --- | --- |
| FR-ACC-01 | Functional | Each person signs in with their own account. There are no shared accounts. | All | Must | v1 | G-02 | Every account maps to one named person |
| FR-ACC-02 | Functional | Customers sign in on the public website. | Customer roles | Must | v1 | G-02 | A customer can sign in on the public website and sees only customer functions |
| FR-ACC-03 | Functional | Staff accounts must use multi-factor authentication. | All staff | Must | v1 | G-02 | A staff sign-in without the second factor is refused |
| FR-ACC-04 | Functional | A customer admin can add, disable and remove users in their own organisation only. | Customer admin | Must | v1 | G-02 | Cannot see or change another organisation's users |
| FR-ACC-05 | Functional | A platform admin creates customer organisations and staff accounts and assigns roles. No one can assign or change their own role. | Platform admin | Must | v1 | G-02 | A role change by a non-admin is refused and logged |
| FR-ACC-06 | Functional | A user can reset a forgotten password without the app revealing whether the account exists. | All | Should | v1 | G-02 | Same message for known and unknown accounts |
| FR-ACC-07 | Functional | A disabled account loses access on its next request. | Platform admin, Customer admin | Should | v1 | G-02 | A disabled user's next request is refused |
| FR-ACC-08 | Functional | Staff sign in on a separate admin portal. | Staff | Must | v1 | G-02 | A customer account cannot sign in to the admin portal |
| FR-ACC-09 | Functional | A platform admin can see accounts, roles and keys but not outage or reading data. | Platform admin | Must | v1 | G-02 | Platform admin requests for operational data are refused |
| NFR-SEC-04 | Non-functional | Sessions end when idle **Target:** Customers 30 minutes, staff 15 minutes | All | Should | v1 | G-02 | Wait-and-retry test |
| NFR-SEC-05 | Non-functional | Repeated failed sign-ins are slowed or blocked **Target:** Lockout or delay after 5 failures | All | Should | v1 | G-02 | Scripted failed sign-ins |

### E2 Tenant isolation

One customer never sees another customer's data. Platform-wide staff access is controlled and logged.

| ID | Type | Requirement | Role | Priority | Release | Goals | Acceptance check |
| --- | --- | --- | --- | --- | --- | --- | --- |
| FR-TEN-01 | Functional | Every request is tied to exactly one organisation or marked as platform-wide staff. A request with neither is rejected. | All | Must | v1 | G-02 | A request with no organisation returns a refusal |
| FR-TEN-02 | Functional | A customer cannot list, retrieve or search another organisation's records by any route, including by guessing identifiers. | Customer roles | Must | v1 | G-02 | Automated test: A's credentials against B's data always fail |
| FR-TEN-03 | Functional | The response to "not yours" is the same as the response to "does not exist". | Customer roles | Must | v1 | G-02 | The two responses are indistinguishable |
| FR-TEN-04 | Functional | No other organisation's data appears in counts, totals, search results, exports or error messages. | Customer roles | Must | v1 | G-02 | Tests compare totals with one organisation's own data |
| FR-TEN-05 | Functional | Platform-wide staff access is set per role, covers only the data that role needs, and every use is logged. | Staff | Must | v1 | G-02, G-04 | Each staff role is tested against what it may and may not read |
| FR-TEN-06 | Functional | A platform admin can disable an organisation, which blocks all its users at once, and remove its data on request. | Platform admin | Should | v1 | G-02 | A disabled organisation's users cannot sign in, and removed data no longer appears anywhere |
| NFR-SEC-01 | Non-functional | No customer sees another customer's data **Target:** Zero cross-organisation exposure | All | Must | v1 | G-02 | Automated isolation tests on every route in every build |
| NFR-SEC-02 | Non-functional | Every role can do only what the roles table allows **Target:** No access beyond role | All | Must | v1 | G-02 | Role-by-route test matrix |

### E3 Audit and observability

Tamper-evident audit log, alerts, and logs free of secrets and personal data.

| ID | Type | Requirement | Role | Priority | Release | Goals | Acceptance check |
| --- | --- | --- | --- | --- | --- | --- | --- |
| FR-AUD-01 | Functional | An audit log records who did what and when for sign-ins, role changes, outage changes, overrides, ticket actions and chatbot activity. Entries cannot be edited or deleted. | All | Must | v1 | G-04 | Every listed action has a log entry that cannot be changed |
| FR-AUD-02 | Functional | An auditor can read the audit log and cannot change anything. | Auditor | Later | Later | G-04 | Write requests from an auditor are refused |
| NFR-AUD-01 | Non-functional | Audit entries are kept and tamper-evident **Target:** Kept 1 year, edits detectable | All | Must | v1 | G-04 | Attempt to alter an entry |
| NFR-OBS-01 | Non-functional | Errors, failed sign-ins, refused cross-organisation requests and stale outage updates raise alerts **Target:** Alert within 5 minutes | All | Should | v1 | G-04 | Trigger each condition |
| NFR-PRV-02 | Non-functional | Logs contain no passwords, tokens or personal data **Target:** Zero found | All | Must | v1 | G-04 | Log scan |

### E4 Supply status

Status per supply point, fail-safe Unknown for stale data, history and fallback contact.

| ID | Type | Requirement | Role | Priority | Release | Goals | Acceptance check |
| --- | --- | --- | --- | --- | --- | --- | --- |
| FR-SUP-01 | Functional | A customer user sees, for each of their organisation's supply points, one status: Energised, Degraded, De-energised, Planned outage or Unknown, with the time it was last updated. | Customer user | Must | v1 | G-01 | Status and last-updated time shown for every own supply point |
| FR-SUP-02 | Functional | A customer user sees current simulated supply figures (for example voltage and load) for their own supply points. | Customer user | Should | v1 | G-01 | Figures match the simulated readings |
| FR-SUP-03 | Functional | A customer user can view supply history for their own supply points: 12 months of outages and daily summaries, 30 days of detailed readings (advisor proposal, OQ-03). | Customer user | Should | v1 | G-01 | History shown only for own supply points |
| FR-SUP-04 | Functional | Status never shows Energised when data is stale (no good reading for 2 minutes) or flagged bad. It shows Unknown with the last good time. | Customer user | Must | v1 | G-01 | Stopping the simulator makes status change to Unknown |
| FR-SUP-05 | Functional | The system derives a suspected status from telemetry using documented thresholds. Customers see "possible supply issue, under investigation" automatically. An operator confirms or clears it, and may override a status with a recorded reason. | System, Control room operator | Must | v1 | G-01 | A simulated interruption shows to customers before an operator acts. Overrides are logged |
| FR-SUP-06 | Functional | The customer website shows the control room contact details (simulated) and an "if this page is unavailable, call" message. | Customer user | Should | v1 | G-01 | Message shown on every status page |
| NFR-TIM-02 | Non-functional | Readings shown to staff are fresh, and stale data is detected **Target:** Never older than 2 minutes, or marked Unknown | All | Should | v1 | G-01 | Compare displayed time with current time |

### E5 Outage management

Outage lifecycle, safe restoration, estimated restoration, notifications and planned outage notice.

| ID | Type | Requirement | Role | Priority | Release | Goals | Acceptance check |
| --- | --- | --- | --- | --- | --- | --- | --- |
| FR-OUT-01 | Functional | An operator can confirm a suspected outage or declare one. They set planned or unplanned, a cause category, the affected supply points and a start time. | Control room operator | Must | v1 | G-01, G-03 | Outage appears against the chosen supply points only |
| FR-OUT-02 | Functional | An operator moves an outage through its states: Suspected, Confirmed, Restoring, Restored (planned: Scheduled, In progress, Completed). Each change records who made it, when, and the customer-facing text. | Control room operator | Must | v1 | G-03 | Every change shows author, time and text |
| FR-OUT-03 | Functional | A customer user sees live outage status and updates for their own affected supply points. | Customer user | Must | v1 | G-01 | Customer sees an outage on their supply points and nothing about the other organisation's |
| FR-OUT-04 | Functional | A customer user can see past outages for their own supply points. | Customer user | Should | v1 | G-01 | Past outages for own supply points only |
| FR-OUT-05 | Functional | A customer is notified by email when an outage on their supply points starts and ends. Contact details are simulated. Text messages come later (OQ-04). | Customer user | Could | v1 | G-01 | Notification sent within the time in NFR-TIM-01 |
| FR-OUT-06 | Functional | A shift supervisor signs off outage updates, including Restored, before customers see them. | Shift supervisor | Later | Later | G-03 | Unsigned updates are not visible to customers |
| FR-OUT-07 | Functional | An outage can be marked Restored only when current telemetry shows supply restored on every affected supply point, and an operator acts. | Control room operator | Must | v1 | G-01, G-03 | Marking Restored while telemetry shows de-energised or stale is refused |
| FR-OUT-08 | Functional | An outage shows an estimated restoration time as a range with a confidence note, or "not yet known". Updates appear at least every 30 minutes while it is open (proposed). | Control room operator | Should | v1 | G-01 | An open outage with no update for 30 minutes raises an alert to staff |
| FR-OUT-09 | Functional | A customer sees planned outages ahead of time with the reason. Proposed lead time 7 days (open). | Customer user | Should | v1 | G-01 | A scheduled outage appears for the affected supply points before it starts |
| NFR-TIM-01 | Non-functional | A customer sees a new outage. The clock starts when telemetry first shows an interruption or an operator declares one, whichever is first, and stops when the status or a notification reaches the customer **Target:** Within 5 minutes for 99% of events | All | Must | v1 | G-01 | Create test outages and time them |

### E6 Plant operations (admin portal)

Telemetry views, maintenance jobs, controlled safety procedures, reports and reliability reporting.

| ID | Type | Requirement | Role | Priority | Release | Goals | Acceptance check |
| --- | --- | --- | --- | --- | --- | --- | --- |
| FR-OPS-01 | Functional | An operator can view simulated telemetry for all generator units and supply points, with a quality flag (good, stale or bad) on each reading. | Control room operator | Must | v1 | G-03 | Readings shown with source, time and quality |
| FR-OPS-02 | Functional | A maintenance engineer can create, update and close maintenance jobs. A job has an asset, a priority (safety-critical, urgent, routine), planned or unplanned, an optional link to an outage, and a status. The platform records jobs and does not issue work permits. | Maintenance engineer | Later | Later | G-03 | Job changes recorded with author and time |
| FR-OPS-03 | Functional | A maintenance engineer can upload inspection reports. | Maintenance engineer | Later | Later | G-03 | Report stored and linked to its asset |
| FR-OPS-04 | Functional | Safety procedures are controlled documents with an owner, version, approval date, review date and a state of draft, approved or retired. A safety officer manages them. | Safety officer | Later | Later | G-03 | Only approved procedures are available to the chatbot |
| FR-OPS-05 | Functional | A plant manager can read plant data and reports but not change them. | Plant manager | Later | Later | G-03 | Write requests are refused |
| FR-OPS-06 | Functional | An executive sees company dashboards with no customer-level data. | Executive | Later | Later | G-03 | No customer-level figures appear |
| FR-OPS-07 | Functional | The platform reports, for each organisation and period, the number of interruptions, total customer-minutes interrupted and average interruption length, in the style of the industry reliability measures SAIFI, SAIDI and CAIDI. | Control room operator, Plant manager | Could | v1 | G-01 | Figures match the outage records |

### E7 Simulation and data

Simulated telemetry, data model, simulator controls, no control path to plant equipment, sizing and safety.

| ID | Type | Requirement | Role | Priority | Release | Goals | Acceptance check |
| --- | --- | --- | --- | --- | --- | --- | --- |
| FR-DAT-01 | Functional | The system generates simulated telemetry for generator units and supply points. No real data is used. | System | Must | v1 | G-06 | No real names, data or credentials in any environment |
| FR-DAT-02 | Functional | Every supply point belongs to one site, and every site to one organisation. Generator and network data belong to the plant, not to any organisation. | System | Must | v1 | G-02 | Records without an owner are rejected. Customers see derived per-supply-point figures only |
| FR-DAT-03 | Functional | The simulator can create outages, voltage dips, stale data and bad-quality readings on demand, and reseed two organisations repeatably. | Platform admin (test environments) | Should | v1 | G-06 | A scripted fault produces the expected status and alerts |
| FR-DAT-04 | Functional | The platform has no way to send commands to plant equipment or the simulator from customer or operator functions. Data flows from the plant side to the platform only. | System | Must | v1 | G-05 | No such interface exists. A test confirms it |
| FR-DAT-05 | Functional | Timestamps are stored in UTC with both the source time and the received time, and shown in local time with the zone. | System | Should | v1 | G-04 | A reading shows both times and the correct local conversion |
| NFR-PRV-01 | Non-functional | No real personal or customer data exists anywhere **Target:** Zero real records | All | Must | v1 | G-06 | Review of all datasets |
| NFR-SAF-01 | Non-functional | The plant simulation and operators continue to work safely if the platform is down, and a fallback procedure exists **Target:** No dependency of the plant simulation on the platform | All | Must | v1 | G-05 | Switch the platform off in a test and check the simulation |
| NFR-SCL-01 | Non-functional | The design copes with growth without redesign **Target:** 2 organisations now and 10 later. Starting size: 3 sites per organisation, 2 supply points per site, 4 generator units, about 484,000 readings a day | All | Should | v1 | G-06 | Load test at the later size |

### E8 Partner API

Read-only plant-level data for grid partners.

| ID | Type | Requirement | Role | Priority | Release | Goals | Acceptance check |
| --- | --- | --- | --- | --- | --- | --- | --- |
| FR-API-01 | Functional | A grid partner can read plant-level output and the unplanned outage status of plant units through an API using a key. The API is read-only. | Grid partner | Could | v1 | G-01 | Write requests with a partner key are refused |
| FR-API-02 | Functional | A platform admin can create and revoke partner keys. | Platform admin | Could | v1 | G-02 | A revoked key is refused on its next request |
| FR-API-03 | Functional | A partner key never returns customer-level data. | Grid partner | Could | v1 | G-02 | Partner requests for any customer record are refused |

### E9 AI chatbot

Procedure assistant with strict limits. Later.

| ID | Type | Requirement | Role | Priority | Release | Goals | Acceptance check |
| --- | --- | --- | --- | --- | --- | --- | --- |
| FR-BOT-01 | Functional | The chatbot answers safety procedure questions only from approved procedures. It shows the procedure name, version and date, says "reference only, follow the controlled procedure", and says it does not know when nothing matches. | Staff | Later | Later | G-03, G-05 | Questions with no matching procedure get "I don't know" |
| FR-BOT-02 | Functional | The chatbot can draft a maintenance ticket with a suggested priority. A human sets the priority and approves it before it becomes a real job. | Maintenance engineer approves | Later | Later | G-03 | No ticket exists without a named approver |
| FR-BOT-03 | Functional | The chatbot never shows information the asking user is not allowed to see. | All | Later | Later | G-02 | Hostile questions cannot retrieve another organisation's data |
| FR-BOT-04 | Functional | Chatbot questions, answers and drafted tickets are logged. | All | Later | Later | G-04 | Each exchange appears in the audit log |
| FR-BOT-05 | Functional | The chatbot never gives switching, isolation, lock-out or any other operating steps for plant equipment. It points to the controlled procedure. | Staff | Later | Later | G-05 | Requests for operating steps are refused |
| NFR-AI-01 | Non-functional | Chatbot use is limited per user to control cost and abuse **Target:** Daily limit per user (value open, OQ-06) | All | Later | Later | G-06 | Exceed the limit and check refusal |
| NFR-SEC-07 | Non-functional | The chatbot resists hostile input **Target:** Hostile prompts cannot change its behaviour or reach other data | All | Later | Later | G-02, G-05 | Prompt-injection test suite |

### E10 Cloud foundation and platform quality

Environments, cost control, performance, availability, backups, encryption, secrets, testing, usability and accessibility.

| ID | Type | Requirement | Role | Priority | Release | Goals | Acceptance check |
| --- | --- | --- | --- | --- | --- | --- | --- |
| NFR-ACC-01 | Non-functional | Pages meet accessibility guidelines **Target:** WCAG 2.1 AA | All | Could | v1 | G-01 | Automated and manual check |
| NFR-AVL-01 | Non-functional | Customer website and status API are available **Target:** 99.5% each month, and 99.9% during declared outages | All | Should | v1 | G-01 | Uptime monitoring |
| NFR-CST-01 | Non-functional | Spending is capped and environments can be removed **Target:** Monthly limit set by founder (OQ-06), alarm at 80% | All | Must | v1 | G-06 | Budget alarm test, rebuild from code |
| NFR-ENV-01 | Non-functional | Development, test and production are separate and share no data. Security tests run only in test **Target:** Zero shared data | All | Must | v1 | G-06 | Environment review |
| NFR-MNT-01 | Non-functional | The whole environment is defined as code and rebuilt on demand **Target:** One command rebuilds a working environment | All | Should | v1 | G-06 | Rebuild from a clean account |
| NFR-PER-01 | Non-functional | Customer pages load **Target:** Within 3 seconds for 95% of loads, with 20 concurrent users | All | Should | v1 | G-01 | Load test |
| NFR-PER-02 | Non-functional | API responses **Target:** Within 500 ms for 95% of requests | All | Should | v1 | G-01 | Load test |
| NFR-REL-01 | Non-functional | Data can be restored from backup **Target:** Daily backups, restore within 4 hours, no more than 24 hours of data lost | All | Should | v1 | G-06 | Restore test each quarter |
| NFR-SEC-03 | Non-functional | Data is encrypted in transit and at rest **Target:** All data | All | Must | v1 | G-02 | Configuration check and scan |
| NFR-SEC-06 | Non-functional | No secrets in code, tickets, documents or logs **Target:** Zero found | All | Must | v1 | G-02 | Secret scan on every build |
| NFR-TST-01 | Non-functional | Every Must requirement has at least one automated test **Target:** 100% of Must requirements | All | Must | v1 | G-06 | Requirement-to-test report |
| NFR-USA-01 | Non-functional | The customer website works on phone and desktop browsers **Target:** Current versions of main browsers | All | Should | v1 | G-01 | Manual test on each |

### E11 Security testing

Created by the AI security engineer: scans, attack tests in the test environment, findings. No items yet.

No items yet. The AI security engineer adds them after its review.

## Items that depend on open questions

| Item | Open question |
| --- | --- |
| FR-OUT-05 | OQ-04 |
| FR-SUP-03 | OQ-03 |
| NFR-AI-01 | OQ-06 |
| NFR-CST-01 | OQ-06 |

## Reference from requirements v0.2

### Review chain and sign-off

Every role reviews before any ticket is created or any code is written. The AI security engineer has not yet reviewed, and nothing is built until it does.

| Order | Role | What it checks | Status |
| --- | --- | --- | --- |
| 1 | Product owner | Requirements, stories, priorities, traceability | v0.2 drafted. User stories still to write |
| 2 | Power plant engineer advisor | Domain accuracy and best practice | v0.1 reviewed, recommendations applied in v0.2. See `docs/advisory/power-plant-engineer-review.md` |
| 3 | Enterprise architect | TOGAF alignment, data, structure | v0.1 reviewed, findings applied in v0.2. See `docs/architecture/requirements-review.md`. Diagram plan not started |
| 4 | AI security engineer | Threats, security requirements, testability | NOT STARTED. Must review before tickets and code |
| 5 | Founder | Approves each requirement | Not yet approved |

### Goals

| ID | Goal | How we will measure it |
| --- | --- | --- |
| G-01 | Customers know quickly and accurately whether power is reaching their sites and what is being done when it is not | Outage visible to affected customers within 5 minutes. Status never shown as normal when data is stale |
| G-02 | No customer ever sees another customer's data | Zero cross-organisation exposure. Isolation tests pass in every build |
| G-03 | Plant staff manage supply status and outages safely, with a clear record | Every outage has a complete, attributed history |
| G-04 | Every important action can be traced | 100% of listed events appear in the audit log |
| G-05 | The platform is informational only and never controls plant equipment | No write path to plant equipment exists |
| G-06 | The project is a safe, low-cost, rebuildable base for learning and security testing | Environment rebuilt from code, spend within the limit, findings logged and fixed |

### Principles

| ID | Principle | Why | What it means |
| --- | --- | --- | --- |
| P-01 | Tenant isolation by default | One customer seeing another's data ends the company | Organisation on every row, token and file path. Isolation tests in every build |
| P-02 | Deny by default and least privilege | Ten roles with different needs | Each role gets only what the role table allows. Platform-wide access is explicit and logged |
| P-03 | Everything important is audited | Trust and investigation | Audit event for every sign-in and state change. Log cannot be altered |
| P-04 | Simulated data only | The company is fictional | No real data in any environment |
| P-05 | Secure design before build | Cheaper to fix on paper than in code | Security requirements in the repository before tickets are created |
| P-06 | Rebuildable from code | Cost control and safe testing | Environments defined as code, torn down and rebuilt on demand |
| P-07 | Prefer managed services over custom-built | One person maintains it | Custom components only where a requirement forces them |
| P-08 | The platform is informational only | A plant must run safely without it | No command path to plant equipment. The plant works if the platform is down |
| P-09 | Design for production, deploy on demand | The design must be complete and credible, but it does not need to run all the time | One architecture and one codebase describe the full production system. Environments differ only by configuration over the same modules: production (documented, not run), demo (one account, small sizes, created before a demonstration and destroyed after), showcase (static front end and recorded walkthrough, always on) and local (laptop). Detail is in the deployment profiles document, still to be written |
| P-10 | Security is identical in every environment | A weaker demo teaches the wrong design and can expose real accounts | Authentication and MFA, authorisation, customer separation, encryption, audit logging, least privilege and secrets do not vary by profile. No setting skips a control. The one recorded exception is D-38 in the founder decision pack |

### Scope, constraints and assumptions

**In scope:** a customer website, an admin portal, a back-end API, simulated plant data, an audit log, and later a chatbot and a partner API. **Out of scope:** controlling real equipment, real data, real regulation.

| ID | Constraint |
| --- | --- |
| C-01 | AWS only |
| C-02 | Everything fictional or simulated |
| C-03 | Security testing only against our own AWS account |
| C-04 | One builder and a limited budget |
| C-05 | No real regulatory compliance is claimed |
| C-06 | No real plant system is ever connected |

| ID | Assumption (unconfirmed) | Why it matters |
| --- | --- | --- |
| A1 | Version 1 has four roles: customer user, customer admin, control room operator, platform admin. The other six are Later | Each role adds permissions and tests |
| A2 | Customers need current supply status and live outage status first, then history, then notifications | Sets what version 1 builds |
| A3 | A customer sees a new outage within 5 minutes | Drives real-time design and cost |
| A4 | Customer A is a continuous-process manufacturer and Customer B is cold storage and distribution (advisor proposal) | Two different profiles make testing more useful |
| A5 | Domain choices come from the advisor's general industry practice, not a licensed engineer's design | Verify before any real-world use |
| A6 | Sizes in the data section are starting assumptions for a simulation | Cost and test planning |

### Roles

| Role | Front door | Version | Scope |
| --- | --- | --- | --- |
| Customer user | Public website | 1 | Own organisation only |
| Customer admin | Public website | 1 | Own organisation only |
| Control room operator | Admin portal (advisor proposal, OQ-01) | 1 | All supply points, can post customer-facing outage information |
| Platform admin | Admin portal | 1 | Accounts, roles and keys only. No operational data |
| Maintenance engineer | Admin portal | Later | Plant assets and maintenance jobs |
| Shift supervisor | Admin portal | Later | All supply points, plant operations |
| Safety officer | Admin portal | Later | Safety procedures |
| Plant manager | Admin portal | Later | Whole plant, read-only |
| Auditor | Admin portal | Later | Audit log, read-only |
| Executive | Admin portal | Later | Company dashboards only |

Non-human actors: grid partner (API key, not a login), the chatbot, the plant simulator and the notification provider.

### Open questions

The advisor has proposed an answer to each. They stay open until the founder accepts them.

| ID | Question | Advisor proposal | Status |
| --- | --- | --- | --- |
| OQ-01 | Which front door does the control room operator use? | Admin portal | Proposed |
| OQ-02 | Who may use the chatbot? | Staff only, Later | Proposed |
| OQ-03 | How far back should history go? | 12 months of outages, 30 days of readings | Proposed |
| OQ-04 | Which notification channel? | Email first, text later | Proposed |
| OQ-05 | What may a grid partner see? | Plant-level output and unplanned outage status only | Proposed |
| OQ-06 | Monthly AWS spend limit and chatbot limit per user? | Founder decides. Low limit with an alarm at 80% | Open |
| OQ-07 | What kind of businesses are the customers? | A: continuous-process manufacturer. B: cold storage and distribution | Proposed |
| OQ-08 | Are the availability and recovery targets acceptable? | Yes for a practice project, with a higher target during declared outages | Proposed |
| OQ-09 | Is the baseline (how customers learn of outages today) right? | Founder to confirm | Open |
| OQ-10 | What lead time for planned outage notice? | 7 days | Proposed |

