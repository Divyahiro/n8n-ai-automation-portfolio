# Wikipedia research agent

* **Status:** In Progress
* **Workflow File:** [workflow.json](./workflow.json)

## Overview
Prototype tool-calling AI agent designed to accept dynamic factual queries via webhook, retrieve reference content via the **Wikipedia Tool**, and return concise JSON answers.

## Workflow Architecture
`Webhook (GET)` → `AI Agent` (`[Groq / OpenAI]` + `Wikipedia Tool`) → `Respond to Webhook`

## Key Nodes & Stack
Webhook, AI Agent (autonomous tool-calling), Wikipedia Tool, Respond to Webhook, `[Groq / OpenAI LLM]`.

## Remaining Steps
* `[Edit as needed]` Complete live webhook query testing across single- and multi-step Wikipedia lookups.
* Verify JSON formatting and fallback responses when queries return empty or ambiguous matches.

![Wikipedia research agent canvas (in-progress layout)](./screenshot.png)
*Canvas screenshot reflects the current workflow architecture; end-to-end execution testing is still in progress.*
