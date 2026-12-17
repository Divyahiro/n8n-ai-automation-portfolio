# Daily News Summarizer

* **Status:** In Progress
* **Workflow File:** [workflow.json](./workflow.json)

## Overview
Designed to fetch top technology headlines daily, summarize them into 3 concise bullet points with **Google Gemini**, and archive each digest in **Google Sheets**—aimed at saving an estimated 5+ hours per week compared with manual scanning.

## Workflow Architecture
`Schedule Trigger` (`0 9 * * *`) → `HTTP Request` (NewsAPI with Header Auth) → `Function` (extract top 5 titles) → `Google Gemini` (3-bullet summary) → `Google Sheets (Append Row)`

## Key Nodes & Stack
Schedule Trigger (Cron), HTTP Request (REST API & Header Auth), Function (JavaScript), Google Gemini, Google Sheets.

## Remaining Steps
* `[Edit as needed]` Complete NewsAPI, Google Gemini, and Google Sheets credential verification.
* Run a live scheduled trigger check and add duplicate-headline filtering before logging.

![Daily News Summarizer canvas (in-progress layout)](./screenshot.png)
*Canvas screenshot reflects the current workflow architecture; end-to-end execution testing is still in progress.*
