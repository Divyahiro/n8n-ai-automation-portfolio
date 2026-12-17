# Meeting Minutes Extractor

* **Status:** In Progress
* **Workflow File:** [workflow.json](./workflow.json)

## Overview
Designed to turn raw meeting transcripts into concise summaries and structured action items (`task`, `assignee`) using **Groq** and JavaScript JSON parsing, logging timestamped records into **Google Sheets**.

## Workflow Architecture
`Webhook (POST)` → `Groq Chat Model` (structured JSON prompt) → `Function` (regex JSON extraction & `JSON.parse`) → `Google Sheets (Append Row)`

## Key Nodes & Stack
Webhook, Groq Chat Model (`llama-3.3-70b-versatile` / `llama-3.1-8b-instant`), Function (JavaScript), Google Sheets, Structured Prompt Engineering.

## Remaining Steps
* `[Edit as needed]` Finish end-to-end webhook testing and verify timestamped row mapping in Google Sheets.
* Add error handling for transcripts where the LLM returns malformed JSON or no action items.

![Meeting Minutes Extractor canvas (in-progress layout)](./screenshot.png)
*Canvas screenshot reflects the current workflow architecture; end-to-end execution testing is still in progress.*
