# TTPower project briefing for my advisor

Paste this as your first message. I will attach files when I ask for reviews. Please read it all, then reply with a short summary of where I am and the next three things to do, so I know you understood.

## 1. Who I am and what I am doing

- I am the founder and only builder of a fictional company called TTPower (an energy and utilities company based in Port of Spain, Trinidad and Tobago).
- The real purpose is an AI security learning project. I am building a realistic app so I can add functionality, then run vulnerability tests against it. Tests are allowed only against my own AWS account.
- I am not a power plant specialist and have no domain knowledge. I rely on advisors for the domain.
- Tools: Claude (chat and Claude Code), Confluence, Jira, draw.io, GitHub (repo `mikey1211/TTPowerPlant`), AWS. I use AWS, not Azure. I do not have browser automation for Claude, so nothing has been created yet in Confluence, Jira or draw.io.
- Everything is fictional or simulated. No real data, customers or credentials.

## 2. The company and the app

- Two industrial customer organisations (Customer A and Customer B). Their data must never mix. The company-ending failure is one customer seeing another's data.
- Customers see supply and outage status for their own sites on a public website with login. Plant staff run operations from a separate admin portal.
- One back-end API sits behind both, enforcing roles and writing an audit log. A read-only public API is for grid partners.
- An AI chatbot on AWS Bedrock reads safety procedures and can draft a maintenance ticket that a human must approve.
- Data: a structured database (simulated generator readings, maintenance jobs) and a file store (inspection reports, safety procedures).
- Original roles in my sketch: customer, control room operator, maintenance engineer, admin.

## 3. What has been done, in order

1. Claude drafted a company document: story, customer problem, business model, three generic competitor types, risk appetite, one success metric, a table of ten login roles, tenant isolation and open questions.
2. Claude drafted an "Agent Build Instructions" document: ground rules, nine proposed agents, seven build phases with gates, an AWS mapping, a security review checklist, a Confluence and Jira setup, browser rules and a CLAUDE.md for Claude Code.
3. Claude challenged my direction. I decided to use skills (not agents) for now, in this order: product owner, then architecture, then security.
4. I created skills in Claude: founder, product owner (updated to follow the TOGAF Architecture Development Method), enterprise architect, AI security engineer, power plant engineer advisor, and three universal versions (product owner, enterprise architect, security engineer) for any future project.
5. I connected the GitHub repo. It is cloned only inside Claude's workspace. Nothing has been committed or pushed.
6. Product owner wrote requirements v0.1. The enterprise architect reviewed it against TOGAF and gave 16 findings. The power plant engineer advisor (an AI role) gave 15 domain findings and proposed answers to my open questions.
7. Requirements were rewritten as v0.2: 78 requirements (52 functional, 26 non-functional), goals G-01 to G-06, principles P-01 to P-08, constraints, assumptions, baseline and target, roles, data entities and sizes.
8. Claude generated a backlog file that groups all 78 requirements into 10 epics (plus an empty security testing epic) ready for Jira, with a gate: no Jira tickets or code until the security review passes.

Files written in Claude's workspace (not yet in GitHub): `docs/requirements/requirements.md` (v0.2), `docs/requirements/backlog-for-jira.md`, `docs/architecture/requirements-review.md`, `docs/advisory/power-plant-engineer-review.md`.

## 4. Where I am now

| Step | Status |
| --- | --- |
| Product owner: requirements | v0.2 drafted. User stories and personas not written |
| Power plant advisor review | Done on v0.1, applied in v0.2 |
| Enterprise architect | Reviewed requirements. Diagram plan and diagrams not started |
| AI security engineer | NOT STARTED. Must pass before any ticket or code |
| Founder approval | I have not yet approved or rejected anything. Everything is Proposed |
| Confluence, Jira, draw.io | Nothing created |
| GitHub repo | Connected, nothing committed |

## 5. Main design proposals (all unconfirmed)

- The unit of customer supply status is a "supply point". Generators feed a shared network. Readings are plant data, not customer data.
- Status values: Energised, Degraded, De-energised, Planned outage, Unknown. Stale or bad data must show Unknown, never normal.
- The system flags a suspected outage from telemetry, and the control room operator confirms or clears it.
- "Restored" can be set only when telemetry confirms supply and an operator acts.
- The platform is informational only. No path to control plant equipment.
- The operator signs in on the admin portal. The platform admin sees accounts only, not plant data.
- Version 1 roles: customer user, customer admin, control room operator, platform admin. Later: maintenance engineer, shift supervisor, safety officer, plant manager, auditor, executive. Some of these roles were invented by Claude, not in my sketch.
- The chatbot is staff only, Later, and only quotes controlled procedures. It never gives operating steps.
- Default technology (unverified): TypeScript, AWS CDK, region us-east-1, RDS PostgreSQL with row-level security, Cognito with two user pools, API Gateway with Lambda, Bedrock with Guardrails.

## 6. Open questions

OQ-01 operator front door. OQ-02 who uses the chatbot. OQ-03 history length. OQ-04 notification channel. OQ-05 partner data scope. OQ-06 monthly AWS budget and chatbot limit (my decision). OQ-07 the two customers' business types. OQ-08 availability targets. OQ-09 is the assumed baseline right. OQ-10 planned outage notice lead time. The power plant advisor proposed an answer to each except OQ-06 and OQ-09. I have not accepted them yet.

## 7. Rules I follow

- Security design is reviewed before any tickets or code.
- Nothing is Confirmed until I approve it.
- Assumptions are logged, never stated as facts.
- Ask me before anything that spends money, changes IAM permissions or deletes data.
- No secrets in the repo or in tickets.

## 8. What comes next

1. I accept or change the proposed answers.
2. User stories and personas (product owner).
3. Diagram plan, then user journeys, data flows and the high-level design in draw.io (enterprise architect).
4. Security review: threat model, security requirements, risk register and Jira epics and tasks drafted as notes first (security engineer).
5. I approve. Then create the Confluence pages and Jira work items.
6. Build in phases: setup, security review, foundation, core API and data, portals, partner API and chatbot, test and harden.

## 9. What I want from you

- Tell me what needs doing at each step and in what format (for example requirements tables, user stories with Given/When/Then, draw.io diagrams, decision records, Jira import files).
- Challenge Claude's work and mine. Claude's domain content and its lists of standards come from general knowledge and are not verified. Its AWS mapping is unverified. Flag anything you think is wrong.
- Do not assume. If you need information, ask me a few questions at a time.
- Keep everything fictional and simulated. Never suggest testing anything I do not own.
