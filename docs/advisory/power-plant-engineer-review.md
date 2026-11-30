# Power plant engineer advisor review

**Reviewer:** Power plant engineer advisor (an AI role). **Reviewed:** requirements v0.1 and the enterprise architect review. **Date:** 2026-11-29.
**Status of everything below:** Proposed. The founder accepts or rejects each item.

## Read this first

- TTPower, its plant and both customers are fictional, and all data is simulated.
- The founder is not a power plant specialist, so this advisor answers the domain questions with recommendations. Each answer comes with its reason, so the founder can accept it without needing to verify it.
- This is advice from general, publicly known industry practice. It is not the work of a licensed engineer. Before any real-world use, a qualified engineer must verify it.
- The advisor critiques and adjusts the domain content. It does not replace the security engineer, the architect or the product owner. See the review chain in the requirements file.

## Verdict

The v0.1 requirements show good security intent but treat the plant like a generic business app. A real utility has a particular shape: generators feed a shared network, customers connect at supply points, outages follow a lifecycle, and the platform sits outside the safety-critical systems. The requirements need to reflect that. Fifteen findings follow: 4 High, 6 Medium and 5 Low. Each is applied in requirements v0.2.

## How a plant and its customers connect

This chain is what the data model and diagrams should follow.

1. **Generator units** make the power.
2. **Plant switchyard and network** (shared) carry it. All generators feed the same network.
3. **Supply points** (connection points) are where a customer is connected. A customer site has one or more.
4. **Customer site** uses the power.

The TTPower platform sits outside this chain. It reads data about it and informs people. It never controls it.

## Findings

| ID | Severity | Finding | Best-practice basis | Adjustment in v0.2 |
| --- | --- | --- | --- | --- |
| A-01 | High | The model ties readings and generators to one customer. In practice generators feed a shared network, and a customer's supply is tied to its supply points. Status belongs to the supply point, not to a generator. | Shared network supply | Add supply point as the unit of status. Generators and network data belong to the plant. Changes FR-DAT-02, FR-SUP-01 |
| A-02 | High | Nothing says the platform must never control plant equipment. | Keep information systems and control systems separate. The IEC 62443 approach splits systems into zones joined by monitored conduits, with restricted data flow between them | New principle P-08 and requirement FR-DAT-04: no command path from the platform to plant equipment, and the plant runs safely if the platform is down (NFR-SAF-01) |
| A-03 | High | The app could show "normal" when data is old or bad. A wrong "normal" is worse than no information. | Fail safe: unknown is not normal | FR-SUP-04: stale or bad-quality data shows Unknown with the last good time. FR-OPS-01 shows a quality flag on every reading |
| A-04 | High | The outage lifecycle has only "declare" and "restore". "Restored" is safety-relevant, because customers may restart equipment when told power is back. | Outages move through stages. Customers expect cause, estimated restoration, status of work and repeated updates | FR-OUT-01, -02, -07, -08: planned and unplanned, defined states, cause category, estimated restoration as a range with a confidence note, regular updates, and "Restored" only when telemetry confirms supply and an operator acts |
| A-05 | Medium | Open question: is status automatic or operator-set? Both. The system flags a suspected supply problem from telemetry, and customers see "possible supply issue, under investigation" straight away. The operator then confirms or clears it. | Customers value early information. Waiting for human confirmation delays it. The cost is occasional false alarms, which a wording change handles | FR-SUP-05 and FR-OUT-01. Answers architect question 1 |
| A-06 | Medium | "Normal, reduced, interrupted" is too vague. | Utilities separate a loss of supply from a power quality problem. In reliability reporting, interruptions longer than 5 minutes count as sustained, and shorter ones are momentary | Status values: Energised, Degraded, De-energised, Planned outage, Unknown. Record momentary interruptions separately |
| A-07 | Medium | There is no industry-standard way to measure reliability. | Reliability is commonly reported with SAIDI, SAIFI and CAIDI, defined in IEEE 1366: average interruption duration, frequency and duration per interruption | FR-OPS-07: reliability reporting for each organisation. Could also become a project success measure |
| A-08 | Medium | The architect asked which staff see both organisations. A control room must see the whole system to operate safely, and outages are declared by supply point, not by customer. The platform admin does not need operational data at all. | Least privilege, with operations visibility kept to those who need it | Operators and shift supervisors see all supply points. The platform admin sees accounts, roles and keys only. FR-TEN-05 and FR-ACC-09. Answers architect question 2 |
| A-09 | Medium | The chatbot could be mistaken for an authority on safety. Safety procedures are controlled documents with an owner, version and approval date. | Document control for safety procedures | FR-OPS-04: procedure states draft, approved, retired. FR-BOT-01: show name, version and date, and say "reference only". FR-BOT-05: never give switching, isolation or lock-out steps |
| A-10 | Medium | Maintenance jobs are too thin. | Jobs carry an asset, a priority and a link to any outage. Work on live equipment normally needs a permit to work and an isolation record | FR-OPS-02: asset, priority (safety-critical, urgent, routine), planned or unplanned, outage link. The platform records jobs and does not issue permits. Chatbot tickets are drafts and a human sets the priority |
| A-11 | Low | No advance notice for planned outages. | Planned work is predictable, so notify early with the reason | FR-OUT-09. Proposed lead time 7 days, open for the founder |
| A-12 | Low | If the platform is down, customers have nowhere to turn. | Always give a fallback route | FR-SUP-06: show the control room contact (simulated) and an "if this page is unavailable, call" message |
| A-13 | Low | Timestamps are not specified. | Store one time standard, show local time | FR-DAT-05: store UTC with source time and received time, display local time with the zone |
| A-14 | Low | No sizing. | Needed to cost and test | Starting simulation sizes below. These are starting assumptions for a simulation, not engineering truth |
| A-15 | Low | Several open questions are domain choices the founder cannot judge. | | Answered below |

## Proposed answers to the open questions

The founder accepts or rejects each. OQ-06 is a budget decision for the founder.

| Question | Advisor recommendation | Reason |
| --- | --- | --- |
| OQ-01 Operator front door | Admin portal | Operators are staff and set the status customers rely on. The public website should hold customers only |
| OQ-02 Who uses the chatbot | Staff only, and only in a later version | Customers do not need safety procedures, and it reduces exposure |
| OQ-03 History length | 12 months of outage history and daily summaries, 30 days of detailed readings | Enough for trends without large storage |
| OQ-04 Notification channel | Email first, text later | Cheaper and simpler. Add text when a provider is chosen |
| OQ-05 Partner data scope | Plant-level output and unplanned outage status of plant units only. No customer-level data | Partners need plant status, not customer information |
| OQ-06 Spending limit | Founder decides. Set a low monthly limit with an alarm at 80% | Cost control for a solo practice project |
| OQ-07 Customer types | Customer A: continuous-process manufacturer, sensitive to short interruptions and voltage dips. Customer B: cold storage and distribution, tolerates short interruptions, cares about duration | Two different profiles make the simulation and tests more useful |
| OQ-08 Availability targets | Acceptable for a practice project. Add a higher target during declared outages | The portal is informational and not in the safety loop, but it matters most during an outage |
| Architect Q3 Can one generator supply both customers | Yes. Generators feed a shared network | See A-01 |
| Architect Q4 Principles | Approve P-01 to P-07 and add P-08 (informational only) | See A-02 |
| Architect Q5 Sizing | See next section | |

## Starting simulation sizes

| Item | Proposed size |
| --- | --- |
| Customer organisations | 2 now, design for 10 |
| Sites per organisation | 3 |
| Supply points per site | 2 |
| Generator units at the plant | 4 |
| Measurements per generator unit | 8 |
| Measurements per supply point | 2 |
| Reading interval | Every 10 seconds |
| Readings per day | About 484,000 (56 readings every 10 seconds) |
| Customer users per organisation | 10 users and 2 customer admins |
| Staff accounts | 15 |
| Concurrent users to test | 20 |
| Data considered stale | No good reading for 2 minutes |

## What the security engineer must check next

The advisor's changes raise points for the AI security engineer, who still has to review everything:
- The boundary between the plant simulation and the platform: one-way data flow and no command path.
- The integrity of "Restored" and other status changes, because a wrong status has a physical consequence in a real plant.
- The chatbot never giving operating instructions, and being unable to be talked out of that.
- Platform-wide staff access: which roles, which data, always logged.
- Simulator controls kept out of production.

## Sources

- [US reliability metrics table (SAIDI, SAIFI, CAIDI)](https://www.eia.gov/electricity/annual/html/epa_11_01.html)
- [Rural utilities bulletin defining interruption and major event day under IEEE 1366](https://rd.usda.gov/sites/default/files/UEP_Bulletin_1730A-119.pdf)
- [IEC 62443 zones and conduits (Trend Micro)](https://www.trendmicro.com/en_us/research/20/g/guidelines-related-to-security-in-smart-factories-part-2-system-design-and-security-level-of-iec62443.html)
- [Outage communication framework (EY)](https://www.ey.com/en_us/industries/power-utilities/improving-power-outage-experiences-with-communications)
- [Estimated restoration time with confidence ranges (E Source)](https://www.esource.com/system/files/esource-outage-experience-and-communication.pdf)
