# n8n AI Automation Portfolio

Portfolio of **8 n8n workflow builds and prototypes** designed and self-hosted on **Docker** to automate data capture, LLM classification, structured reporting, uptime monitoring, and document retrieval—supporting my primary Data Analytics and Python projects.

* **Author:** Divya Hirodiya
* **Focus:** AI Workflow Automation
* **Core Stack:** n8n (Self-Hosted via Docker), Groq, Google Gemini, Google Sheets, Gmail, Slack, REST APIs, Webhooks, JavaScript, Telegram, Ollama, Pinecone

> **Current Build Status:** These workflows are active work-in-progress builds and prototypes and are **not all finished or running in live production yet**. Final testing, external credentials, or edge-case handling remain in progress for unfinished flows. Open each folder's `README.md` for its exact completion status and remaining steps.

## Status Guide & Metric Notes
* **`Completed (Tested End-to-End)`** — Workflow nodes, credentials, and routing have been configured and verified with sample test input and expected output.
* **`In Progress (Not Complete)`** — Workflow architecture and core node configuration are drafted and exported as `.json`, while final live credentials, integrations, or end-to-end testing are still pending.

*Note on estimated metrics:* Any time-saving or manual-sorting figures mentioned (such as an estimated 5+ hours/week or 40% reduction) reflect projected savings against a manual baseline workflow rather than measured production logs.

## Workflow Index

| # | Workflow | Core Stack | Status | Folder & Files |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Support Ticket Classifier | Webhook, Groq, Switch, Google Sheets | `[Completed / In Progress]` | [README](./01-support-ticket-classifier/README.md) · [workflow.json](./01-support-ticket-classifier/workflow.json) |
| 2 | Meeting Minutes Extractor | Webhook, Groq, Function (JS), Google Sheets | `[Completed / In Progress]` | [README](./02-meeting-minutes-extractor/README.md) · [workflow.json](./02-meeting-minutes-extractor/workflow.json) |
| 3 | Daily News Summarizer | Schedule, HTTP Request, Function (JS), Google Gemini, Google Sheets | `[Completed / In Progress]` | [README](./03-daily-news-summarizer/README.md) · [workflow.json](./03-daily-news-summarizer/workflow.json) |
| 4 | Gmail Triage | Gmail Trigger, Groq, Switch, Gmail, Slack | `[Completed / In Progress]` | [README](./04-gmail-triage/README.md) · [workflow.json](./04-gmail-triage/workflow.json) |
| 5 | API Monitoring and Alerting | Schedule (5m), HTTP Request, Function (JS), Switch, Slack | `[Completed / In Progress]` | [README](./05-api-monitoring-and-alerting/README.md) · [workflow.json](./05-api-monitoring-and-alerting/workflow.json) |
| 6 | RAG document Q&A | PDF Extraction, Text Splitter, Ollama, Pinecone, AI Agent | `[Completed / In Progress]` | [README](./06-rag-document-qa/README.md) · [indexing](./06-rag-document-qa/indexing-workflow.json) · [query](./06-rag-document-qa/query-workflow.json) |
| 7 | Wikipedia research agent | Webhook, AI Agent, Wikipedia Tool, Respond to Webhook | `[Completed / In Progress]` | [README](./07-wikipedia-research-agent/README.md) · [workflow.json](./07-wikipedia-research-agent/workflow.json) |
| 8 | Telegram content publisher | Webhook, Groq, Function (JS), Split Out, Telegram | `[Completed / In Progress]` | [README](./08-telegram-content-publisher/README.md) · [workflow.json](./08-telegram-content-publisher/workflow.json) |

## Repository Structure
Each numbered folder contains:
* `README.md` — Workflow overview, status (`Completed` or `In Progress`), architecture, and remaining steps (if applicable).
* `workflow.json` — Exported n8n blueprint with credentials excluded (two `.json` files in `06-rag-document-qa/`).
* `screenshot.png` — n8n canvas screenshot showing the node layout and connections.

## How to Import Into n8n
1. Open your self-hosted or cloud n8n instance and create a **New Workflow**.
2. Click the menu (`...`) in the top-right corner and select **Import from File**.
3. Choose any `.json` file from the numbered folders above (saved credentials are intentionally excluded).
4. Add your own API keys or OAuth credentials (Groq, Google Gemini, Google Workspace, Slack, Pinecone, or Telegram) under **Credentials**, then run a test execution.
