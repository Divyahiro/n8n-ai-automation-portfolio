# Telegram content publisher

* **Status:** In Progress
* **Workflow File:** [workflow.json](./workflow.json)

## Overview
Prototype content automation workflow designed to accept a topic via webhook, generate a 3-part short-form post sequence using **Groq**, split individual items in JavaScript, and publish them to a **Telegram** chat or channel.

## Workflow Architecture
`Webhook (POST)` → `Groq Chat Model` → `Function` (split by newline & filter blanks) → `Split Out` → `Telegram`

## Key Nodes & Stack
Webhook, Groq Chat Model (`llama-3.3-70b-versatile` / `llama-3.1-8b-instant`), Function (JavaScript), Split Out, Telegram Node.

## Remaining Steps
* `[Edit as needed]` Connect a production Telegram Bot token and target chat/channel ID.
* Test `Split Out` formatting across multi-line outputs and add safeguards for message-length limits.

![Telegram content publisher canvas (in-progress layout)](./screenshot.png)
*Canvas screenshot reflects the current workflow architecture; end-to-end execution testing is still in progress.*
