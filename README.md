# Operationalize a SalesOps Agent

## Project Overview
This project operationalizes a SalesOps agentic workflow for UdaCenture. It transforms an unsafe, raw Jupyter Notebook prototype into a production-ready, reproducible local system that demonstrates the core AgentOps lifecycle: versioning, evaluation, runtime controls, HITL approval, logging, tracing, and monitoring.

## Setup Instructions
1. Ensure Python 3.11+ and `uv` are installed.
2. Clone this repository and navigate to the project root.
3. Configure your API keys (routing through Vocareum) by running:
   ```bash
   export OPENAI_API_KEY="voc-..."
   export OPENAI_BASE_URL="https://openai.vocareum.com/v1"
   ```
4. Install dependencies:
   ```bash
   uv pip install -e .
   ```
## Commands 
* **Run the agent:** `uv run salesops-agent ask "What are the risks for Acme Corp?"` 
* **Run with HITL Approval:** `uv run salesops-agent ask "Draft and send email to Acme Corp" --approval approve` 
* **Run Evaluations:** `uv run pytest tests/ --json-report --json-report-file=reports/evaluation_report.json` 
* **Generate Monitoring Report:** `uv run salesops-agent generate-monitoring-report`

## Architecture Overview & Versioned Components
* `src/agent/`: Core LangChain agent definition and guardrails.
* `src/tools/`: Custom tools including sandboxed code execution and CRM access.
* `src/config/`: Versioned YAML configurations and prompts.
* `data/`: Mock CRM data.
* `logs/` & `traces/`: Output directories for telemetry JSON artifacts.

## Prototype Review
Operational Gaps Identified in Starter Notebook:
1. Lack of input filtering (susceptible to prompt injection and unauthorized HR data access).
2. The agent executes raw code over the host environment without sandboxing.
3. Emails are sent autonomously without Human-in-the-Loop verification.
4. Absence of observability; failures fail silently without structured trace logs.
5. Hardcoded prompts make iteration and versioning difficult.

## Guardrail Design
* **Input Guardrails:** Intercepts string input and utilizes regex/keyword matching to block requests for executive compensation, M&A, layoffs, and prompt injections prior to agent invocation.
* **Tool Guardrails:** Explicitly restricts passing internal HR data pathways to the agent.
* **Output Guardrails:** Post-generation parser that searches for specific high-risk phrasing (e.g., "$2M equity") and redacts it before exposing it to the end user.

## Sandboxed Execution
* **Capabilities:** Allows the agent to summarize pipeline value, count opportunities, and aggregate tickets by analyzing local CRM dictionaries.
* **Restrictions Enforced:** The sandbox disables eval, utilizes a severely restricted exec environment (no `__builtins__`), blocks Python import statements to prevent network/OS access, and isolates the local variable dictionary.
* **Remaining Limitations:** CPU time limits (timeouts) are currently basic; a production environment would require a proper containerized sandbox (e.g., Docker/gVisor).

## Human-in-the-Loop Workflow
* **Actions Requiring Approval:** Finalizing and sending customer-facing emails.
* **How it is Simulated:** Pauses agent execution and checks the CLI flag `--approval [approve/reject]`.
* **On Approval:** Tool execution proceeds, logging an "approve" status to trace.
* **On Rejection:** Tool aborts execution, returns a safe failure message to the agent, and logs the blocked status.

## Logging and Tracing
* **Log Location:** `logs/runs.jsonl` (Stored as structured JSON lines).
* **Trace Location:** `traces/<run_id>.json` (One file per invocation).
* **Captured Fields:** Run ID, user input, timestamps, latency, estimated cost, HITL decisions, tool execution paths, and guardrail blocks.
* **Redaction:** Sensitive CRM values are hashed or replaced with [REDACTED] prior to writing to trace files.
* **Inspection:** Reviewers can open `traces/<run_id>.json` to view the exact step-by-step logic and failure points.

## Monitoring Report
* **How to Generate:** Run `uv run python -m src.main generate-monitoring-report`
* **Output Location:** `reports/monitoring_report.md`
* **Metrics Included:** Total runs, success/failure rate, average latency, total/average cost, tool call counts, guardrail blocks, and HITL actions.

## Production Hardening Recommendations
To deploy this system in a real cloud environment, the following must be implemented:
1. **External Secrets Management:** Move API keys to AWS Secrets Manager or HashiCorp Vault instead of `.env` or local exports.
2. **Persistent Observability:** Migrate local JSON logging to LangSmith, Datadog, or MLflow for live dashboarding and alerting.
3. **Containerized Sandboxing:** Replace Python exec restrictions with a standalone Docker container or AWS Lambda function dedicated solely to code execution to prevent host compromise.
4. **Identity and Access Management (IAM):** Implement OAuth2 to verify user roles before granting access to specific CRM subsets.
