# Enterprise AI Lead-Ops Agent (n8n + Governance + AI FinOps)

A production-ready, autonomous B2B lead triage and response pipeline built in **self-hosted n8n**. Designed with enterprise **AI Governance**, **Token Economics (AI FinOps)**, and **LLMOps Auditability** out of the box.

## Architecture
`Lead Intake` → `PII Redaction (JS)` → `Tier-1 Triage LLM` → `Smart Model Router` → `Tier-2 Drafting / Zero-Cost Template` → `Human-in-the-Loop (HITL) Approval` → `Airtable Audit & Cost Log`

![Workflow Architecture](./workflow-architecture.png)

## Key Enterprise Features
* **AI Governance (PII Redaction):** Regex-based JavaScript guardrail strips emails, phone numbers, and IDs *before* any payload is sent to external LLM APIs, keeping sensitive contact info isolated locally.
* **AI FinOps (2-Tier Model Routing):** Uses a lightweight model (`Gemini Flash-Lite` / local `Ollama`) to classify incoming leads first. Only `HIGH`-priority B2B leads trigger the Tier-2 reasoning model; `MEDIUM`/`LOW` leads route to a `$0.00` template—cutting token spend by **~70–80%**.
* **Human-in-the-Loop (HITL):** Pauses execution via Gmail's *Send and Wait for Response* gate so a human approves or declines high-value AI drafts before external communication.
* **LLMOps Audit Trail:** Every execution logs `Timestamp`, `Company`, `Priority`, `PII_Redacted`, `Model_Used`, `Est_Cost_USD`, and `HITL_Status` to Airtable.

## Documented ROI Benchmark (Per 1,000 Leads)
| Metric | Manual Process | This AI Playbook | Impact |
| :--- | :--- | :--- | :--- |
| **Triage & Draft Time** | ~83 hrs (5 min/lead) | ~4 hrs (HITL review only) | **~95% time saved** |
| **Est. LLM Token Cost** | ~$2.50 (Frontier on all) | ~$0.22 (80% Tier-1 / 20% Tier-2) | **~91% cost reduction** |
| **Data Privacy Compliance** | Manual / Error-prone | 100% automated PII masking | **Zero raw PII leaked** |

## Demo Video
* [Watch 2-Minute Live Walkthrough](https://drive.google.com/file/d/132-wn7iBbOXftrS0DpJ1r6yhNPnXBdLL/view?usp=drive_link)

## Quick Setup
1. Import `enterprise-lead-ops-workflow.json` into n8n.
2. Add your **Google Gemini**, **Gmail**, and **Airtable** credentials.
3. Create an Airtable table named `AI_Audit_Log` with columns: `Timestamp`, `Company`, `Priority`, `PII_Redacted`, `Model_Used`, `Est_Cost_USD`, `HITL_Status`.
4. Click **Execute Workflow** and approve the incoming HITL email.
