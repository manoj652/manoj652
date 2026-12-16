# Hi, I'm Manoj

I build AI agents for banking: payments, lending, risk, compliance and data migration. The agent does the
investigation and the drafting. Tested code does the maths and enforces the limits, and people sign off the decisions
that matter.

## Start here

| Project | What it does |
|---|---|
| [**ledger-ops-agent**](https://github.com/manoj652/ledger-ops-agent) | Reconciles bank cash accounts. Claude works each break; nothing posts until a named person approves it. |
| [**aml-investigation-agent**](https://github.com/manoj652/aml-investigation-agent) | Investigates money-laundering alerts with detection rules and a money-flow graph, then drafts the report for an analyst. |
| [**cre-underwriting-copilot**](https://github.com/manoj652/cre-underwriting-copilot) | Underwrites commercial real estate loans: computes DSCR, LTV and debt yield, and checks the broker's claims. |
| [**multi-agent-bank**](https://github.com/manoj652/multi-agent-bank) | A router and three specialist agents behind an MCP gateway, where each agent sees only its own tools. |
| [**db-migration-validator**](https://github.com/manoj652/db-migration-validator) | Proves what changed when SQL Server or Oracle moves to the cloud. [Live demo](https://manoj652.github.io/db-migration-validator/) |
| [**db-code-converter**](https://github.com/manoj652/db-code-converter) | Converts T-SQL and PL/SQL to PostgreSQL and flags what it can't convert safely. [Live demo](https://manoj652.github.io/db-code-converter/) |

## Open source

I contribute to [**TokenTelemetry**](https://github.com/VasiHemanth/tokentelemetry), a local dashboard by
[Hemanth Vasi](https://github.com/VasiHemanth) that shows what AI coding agents did and what they cost, across Claude
Code, Codex, Cursor, Gemini CLI and more. [My pull requests](https://github.com/VasiHemanth/tokentelemetry/pulls?q=is%3Apr+author%3Amanoj652) ·
[Website](https://tokentelemetry.com/)

## How I build agents

- **Numbers come from code.** Balances, ratios and prices are computed by tested engines, not by the model.
- **Limits live in code, not in the prompt.** Agents act only through allow-listed, validated tools.
- **Everything is on the record.** Audit logs are hash-chained, so edits and deletions show up.
- **Evals run in CI.** An offline model replays the agents, so they can be scored without an API key.

The agent demos use synthetic data.

<details>
<summary><b>All 33 banking projects</b></summary>

<br>

| Area | Projects |
|---|---|
| Payments and treasury | [payment-repair-agent](https://github.com/manoj652/payment-repair-agent) · [payments-ops-agent](https://github.com/manoj652/payments-ops-agent) · [liquidity-agent](https://github.com/manoj652/liquidity-agent) · [treasury-forecast-agent](https://github.com/manoj652/treasury-forecast-agent) |
| Core banking | [ledger-ops-agent](https://github.com/manoj652/ledger-ops-agent) · [eod-batch-agent](https://github.com/manoj652/eod-batch-agent) · [cobol-modernization-agent](https://github.com/manoj652/cobol-modernization-agent) · [multi-agent-bank](https://github.com/manoj652/multi-agent-bank) |
| Lending and real estate | [loan-servicing-agent](https://github.com/manoj652/loan-servicing-agent) · [financial-spreading-agent](https://github.com/manoj652/financial-spreading-agent) · [cre-underwriting-copilot](https://github.com/manoj652/cre-underwriting-copilot) · [cre-portfolio-monitor-agent](https://github.com/manoj652/cre-portfolio-monitor-agent) · [cmbs-surveillance-agent](https://github.com/manoj652/cmbs-surveillance-agent) |
| Fraud and compliance | [aml-investigation-agent](https://github.com/manoj652/aml-investigation-agent) · [sanctions-triage-agent](https://github.com/manoj652/sanctions-triage-agent) · [kyc-onboarding-agent](https://github.com/manoj652/kyc-onboarding-agent) · [fraud-ops-agent](https://github.com/manoj652/fraud-ops-agent) · [dispute-resolution-agent](https://github.com/manoj652/dispute-resolution-agent) |
| Markets | [derivatives-pricing-mcp](https://github.com/manoj652/derivatives-pricing-mcp) · [rates-desk-copilot](https://github.com/manoj652/rates-desk-copilot) · [fx-quote-agent](https://github.com/manoj652/fx-quote-agent) · [collateral-agent](https://github.com/manoj652/collateral-agent) · [market-sim-agents](https://github.com/manoj652/market-sim-agents) |
| Risk and capital | [capital-planning-agent](https://github.com/manoj652/capital-planning-agent) · [stress-scenario-agent](https://github.com/manoj652/stress-scenario-agent) |
| Retail and wealth | [banking-assistant-agent](https://github.com/manoj652/banking-assistant-agent) · [spend-insights-agent](https://github.com/manoj652/spend-insights-agent) · [robo-advisor-agent](https://github.com/manoj652/robo-advisor-agent) |
| Data, cloud and security | [db-migration-validator](https://github.com/manoj652/db-migration-validator) · [db-code-converter](https://github.com/manoj652/db-code-converter) · [data-quality-agent](https://github.com/manoj652/data-quality-agent) · [cloud-compliance-agent](https://github.com/manoj652/cloud-compliance-agent) · [api-security-agent](https://github.com/manoj652/api-security-agent) |

[portfolio-site](https://github.com/manoj652/portfolio-site) puts these in one place, with an agent that answers
questions about them and cites the repo it used.

</details>

## Also

- [CoreGlance](https://github.com/manoj652/CoreGlance) and [CoreTaskManager](https://github.com/manoj652/CoreTaskManager): small Windows tools for seeing what your PC is doing
- [PledgeDrive](https://github.com/manoj652/pledgedrive): encrypted, replicated cloud storage built on spare disk space
- [FasterFold](https://www.youtube.com/@fasterfold-ai): my YouTube channel on AI agents and robotics

**Tools I use most:** Python, TypeScript, C#, SQL, Claude API, MCP, PostgreSQL, GitHub Actions
