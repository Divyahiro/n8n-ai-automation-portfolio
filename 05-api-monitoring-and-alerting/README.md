# API Monitoring and Alerting

* **Status:** In Progress
* **Workflow File:** [workflow.json](./workflow.json)

## Overview
Configured to check REST API endpoints every 5 minutes, evaluate HTTP status codes (`200–299`) and response latency (`>2000ms`) in JavaScript, and send **severity-based Slack alerts** (`Critical` for downtime, `Warning` for slow responses).

## Workflow Architecture
`Schedule Trigger` (`*/5 * * * *`) → `HTTP Request (GET)` → `Function` (status check, latency threshold, ISO timestamp) → `Switch` → `No Operation` (`Healthy`) / `Slack` (`Critical` or `Warning` alert)

## Key Nodes & Stack
Schedule Trigger (Cron), HTTP Request, Function (JavaScript), Switch, No Operation, Slack.

## Remaining Steps
* `[Edit as needed]` Verify Slack alert delivery for both `Critical` and `Warning` branches and confirm scheduled 5-minute polling.
* Optionally add Google Sheets logging to track historical uptime checks.

![API Monitoring and Alerting canvas (in-progress layout)](./screenshot.png)
*Canvas screenshot reflects the current workflow architecture; end-to-end execution testing is still in progress.*
