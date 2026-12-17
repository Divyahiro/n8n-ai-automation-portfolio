# Support Ticket Classifier

* **Status:** In Progress
* **Workflow File:** [workflow.json](./workflow.json)

## Overview
Designed to automate inbound customer support triage by receiving customer messages via webhook, classifying intent with **Groq**, and logging structured ticket records into category-specific **Google Sheets** tabs.

## Workflow Architecture
`Webhook (POST)` → `Groq Chat Model` (`Billing`, `Technical`, `Feature Request`, `General Inquiry`) → `Switch` → `Google Sheets (Append Row)`

## Key Nodes & Stack
Webhook, Groq Chat Model (`llama-3.1-8b-instant` / `llama-3.3-70b-versatile`), Switch (4 category routes + optional fallback), Google Sheets, JSON expressions.

## Remaining Steps
* `[Edit as needed]` Complete final Google Sheets OAuth connection and verify row appends across all four category tabs.
* Add fallback handling for unexpected or ambiguous LLM category labels.

![Support Ticket Classifier canvas (in-progress layout)](./screenshot.png)
*Canvas screenshot reflects the current workflow architecture; end-to-end execution testing is still in progress.*
