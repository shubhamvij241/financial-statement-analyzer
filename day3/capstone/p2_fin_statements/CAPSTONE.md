# Capstone #2 Conversational Financial Statement Analyzer

Name: ____Shubham Vij________ · Lab VM: hgenai_20_ · Date: 12 Dec 2026

> ✏️ How to fill this: write short, plain sentences under each heading (25+ words per section).
> The lines starting with > are hints — they do not count. EY scores this document with the evaluation sheet.
> Tip: run `python day3/labs/lab7_capstone.py` first — it writes graph.mmd and eval_report.md that you can paste here.

## 1. Problem and user
> ✏️ The primary users are credit analysts in Meridian's corporate banking team. They manually review financial statements and annual reports of corporate borrowers, compute financial ratios, and assess credit risk. This process is repetitive, time-consuming, and prone to human error, impacting the bank's risk management and decision-making speed. Automating this with a conversational AI assistant reduces time, improves accuracy, and helps manage credit risk more effectively. Out of scope are non-financial risk factors and detailed audit procedures.

## 2. Architecture
> ✏️ The system flow begins with the understand phase, where the user's query intent and context are identified. Next, the analyse phase applies rules to extract relevant facts and metrics from the financial data. The work phase delegates tasks to specialized agents (numbers analyst, notes reader) that use tools to compute ratios and search notes. The guardrail phase verifies answer consistency and flags any issues. If red flags are detected, the answer is routed for human approval by a senior analyst. Finally, the finalize phase produces the cited, approved answer for the user.

## 3. Integration points and design decisions
> ✏️ The system is built around a team of specialized agents coordinated by a state graph workflow. The key agents are:
**Supervisor:** orchestrates the workflow, deciding which analyst works next and when to stop.
- **Numbers analyst:** computes financial ratios and extracts figures programmatically using dedicated tools.
- **Notes reader:** searches annual report notes for relevant context and verification.
- **Writer:** compiles findings into a concise, cited answer.


## 4. How to run
> ✏️ ## 4. How to run
To run the financial statement analyzer:

- Install required Python packages (listed in `requirements.txt` or `pyproject.toml`).
- Set up environment variables in a `.env` file with keys:
  - `AZURE_OPENAI_ENDPOINT`
  - `AZURE_OPENAI_API_KEY`
  - `CHAT_DEPLOYMENT` (e.g., `gpt-4.1-mini`)
- Run the checker and analysis with:
  ```bash
  python day3/labs/lab7_capstone.py --kit p2_fin_statements
## 5. Agentic depth
> ✏️ The system uses several specialized tools to support multi-step reasoning and ensure accurate, cited answers:

- **compute_ratio:** Calculates financial ratios programmatically from raw data, avoiding reliance on model-generated numbers.
- **trend:** Analyzes financial trends over multiple years to provide context on performance changes.
- **search_notes:** Performs retrieval-augmented generation (RAG) style document search over annual report notes to find relevant citations and explanations.
- **get_figure:** Extracts specific financial figures from the dataset.

These tools are chained by the agents to answer complex queries, combining numeric computations with contextual note retrieval. The system maintains memory and state using a Postgres-backed checkpointer, enabling thread continuity and auditability.

A human-in-the-loop interrupt is integrated via the guardrail and review workflow: any red-flag report triggers a senior analyst review before finalization, ensuring oversight and compliance..

## 6. Enterprise readiness
> ✏️ The system is designed to run primarily on Azure, leveraging Azure OpenAI services for the language model. It can also be deployed on-premises with appropriate infrastructure for data security and compliance.

Connectivity to enterprise systems is achieved via secure APIs and integration with internal databases. The architecture uses a stateless API design combined with a Postgres-backed checkpointer to maintain state and audit trails. Approval workflows are managed through a queue system to ensure scalability and reliability.

Cost per request is monitored and optimized based on usage patterns, with detailed metrics available in `eval_report.md`. Typical latency is within a few seconds, suitable for interactive analyst workflows.

In case the model service is down or unreachable, the system gracefully falls back to cached data and alerts the user to retry later, ensuring no silent failures or data loss.

## 7. Governance and evaluation
> ✏️ (Governance 10% + output quality 5%) Guardrails (input, action, output), who approves what, the audit trail,
> data privacy (PII masking, no real customer data). Paste the golden-test table from eval_report.md and say what failed and why.

## 8. Limitations and next steps
> ✏️ (Documentation 5%) Be honest: 3 limitations you saw, and 3 next steps to take this to production.
