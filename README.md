# Hi, I'm Manoj

I'm a lead engineer. I build AI agents and data migrations for banking, and I'm looking for a **forward deployed
engineer** role: working with a customer to find the real problem, then getting the fix running on the systems they
already have.

**[See a live migration report](https://manoj652.github.io/db-migration-validator/)** ·
**[Read how I'd roll it out with a customer](https://github.com/manoj652/db-migration-validator/blob/main/docs/CUSTOMER_ROLLOUT.md)**

## Selected work

| The customer's problem | What I built | Check it |
|---|---|---|
| A bank moves SQL Server or Oracle to the cloud and has to prove nothing was lost. | [**db-migration-validator**](https://github.com/manoj652/db-migration-validator) compares both sides, reconciles the money, and flags lost encryption or data in the wrong region. | [Live report](https://manoj652.github.io/db-migration-validator/) · [Tests on real databases](https://github.com/manoj652/db-migration-validator/actions/workflows/integration.yml) |
| Old T-SQL and PL/SQL has to run on PostgreSQL and give the same answers. | [**db-code-converter**](https://github.com/manoj652/db-code-converter) converts the code and marks anything it can't convert safely. | [Live report](https://manoj652.github.io/db-code-converter/) · [Equivalence tests](https://github.com/manoj652/db-code-converter/actions/workflows/integration.yml) |
| Failed payments pile up, and a careless retry pays someone twice. | [**payments-ops-agent**](https://github.com/manoj652/payments-ops-agent) is a payment gateway in Python and Spring Boot, with an AI agent that works the failures. | [CI](https://github.com/manoj652/payments-ops-agent/actions/workflows/ci.yml) sends 20,000 commands through both versions and compares every result. |
| Reconciliation takes hours, but finance won't let an AI post to the ledger. | [**ledger-ops-agent**](https://github.com/manoj652/ledger-ops-agent) investigates each mismatch and drafts the entry. A named person approves it before it posts. | [Example run](https://github.com/manoj652/ledger-ops-agent#what-a-run-looks-like) |
| Several AI agents need different access to the same systems. | [**multi-agent-bank**](https://github.com/manoj652/multi-agent-bank) puts an MCP gateway in front, so each agent gets only its own tools. | [Architecture](https://github.com/manoj652/multi-agent-bank#architecture) |

All customer data here is synthetic. CI scores the agents with a scripted offline model, so you can run the demos
without an API key.

## Open source

[**TokenTelemetry**](https://github.com/VasiHemanth/tokentelemetry) is a local dashboard for AI coding agents, created
by [Hemanth Vasi](https://github.com/VasiHemanth).
![GitHub stars](https://img.shields.io/github/stars/VasiHemanth/tokentelemetry?style=flat&label=stars)

- Merged: [CI that runs the full test suite, plus CodeQL and build provenance](https://github.com/VasiHemanth/tokentelemetry/pull/462)
- Merged: [Windows fixes and clearer Claude and Codex traces](https://github.com/VasiHemanth/tokentelemetry/pull/2)
- In review: [an agent that spots unusual AI spend and alerts a team in Slack or Teams](https://github.com/VasiHemanth/tokentelemetry/pull/495)

## How I work

1. **Agree what "right" means with the people who do the work,** then turn it into test cases that run in CI.
2. **Ask for the least access that works.** For example: [read-only grants for each database](https://github.com/manoj652/db-migration-validator/blob/main/docs/permissions.md).
3. **Keep the model away from the maths and the money.** Tested code computes and enforces the limits, and people approve.
4. **Leave something their team can run without me.** For example: [a cut-over runbook](https://github.com/manoj652/db-migration-validator/blob/main/docs/BANKING.md#a-typical-cut-over-runbook).

## Background

I've worked in data and backend engineering since 2016: ETL, streaming, AWS, and moving pipelines and databases to
the cloud. I write mostly Python, SQL and TypeScript, and use Java and C# when a project needs them.

[More banking agents](https://github.com/manoj652?tab=repositories&q=agent&type=source) ·
[FasterFold](https://www.youtube.com/@fasterfold-ai), my YouTube channel on AI agents and robotics
