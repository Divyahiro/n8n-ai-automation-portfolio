# Gmail Triage

* **Status:** In Progress
* **Workflow File:** [workflow.json](./workflow.json)

## Overview
Designed to monitor an inbox for incoming emails, classify them into `Finance`, `Urgent`, or `General` with **Groq**, and route finance emails via **Gmail** or urgent escalations to **Slack**—aimed at reducing manual sorting by an estimated 40%.

## Workflow Architecture
`Gmail Trigger` (`INBOX`) → `Groq Chat Model` (classification) → `Switch` → `Gmail` (forward `Finance`) / `Slack` (`#alerts` for `Urgent`) / End flow (`General`)

## Key Nodes & Stack
Gmail Trigger & Gmail Action (OAuth 2.0), Groq Chat Model, Switch, Slack.

## Remaining Steps
* `[Edit as needed]` Complete Gmail OAuth and Slack channel authorization in n8n.
* Run live inbox tests for all three branches and add retry logic for API rate limits.

![Gmail Triage canvas (in-progress layout)](./screenshot.png)
*Canvas screenshot reflects the current workflow architecture; end-to-end execution testing is still in progress.*
