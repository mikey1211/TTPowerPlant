# TTPowerPlant: working rules for Claude Code

TTPowerPlant is a fictional power plant platform on AWS, built for AI security practice. It is designed for production, built by me, deployed on demand for demonstration. All companies, customers and data are fictional or simulated.

## The rule: design for production, deploy on demand

- One architecture and one codebase describe the full production system.
- Environments differ only by configuration (Terraform settings files over the same modules): production (documented, not run), demo (one account, small sizes, created before a demonstration and destroyed after), showcase (static front end and recorded walkthrough, always on), local (laptop).
- Security never differs between environments: authentication and MFA, authorisation, customer separation, encryption, audit logging, least privilege and secrets. Do not write code or settings that skip a control for a profile. The only recorded exception is D-38 in `docs/requirements/founder-decision-pack.md`.

## Hard limits

- Never deploy, change or delete cloud resources without the founder's explicit go for that run.
- Do not create Jira tickets or application code until the AI security engineer review has passed (principle P-05).
- No real data, secrets, internal hostnames or personal data anywhere.
- Security testing runs only against the founder's own AWS account.

## Decisions already made

- Terraform for infrastructure as code. AWS only. EKS on Fargate for long-running services. Never both EKS and ECS.
- Lambda only for event-driven work. Kinesis for ingestion, SQS for asynchronous work, Aurora PostgreSQL for relational data.
- Region: the founder's closest region (reading: us-east-1, to be confirmed before deployment).
- The chatbot (Amazon Bedrock) is in version 1.

## Documents

- Keep every existing ID. Add new IDs at the end of each range.
- Version every document you change and add a change-history line.
- Make no technology swaps unless the founder asks.
- Small pull requests, one concern each.

## Style

- British English. Neutral, factual tone. No emojis or decorative symbols, no marketing adjectives, no exclamation marks.
- Use "customer" in prose, not "tenant". Existing IDs such as `FR-TEN-01` stay as they are.
- Describe the project as "designed for production, built by me, deployed on demand for demonstration". Never claim real customers, traffic, uptime or tests that did not happen.
