# Support Ticket Classifier

* **Status:** Completed (Tested End-to-End)
* **Workflow File:** [workflow.json](./workflow.json)

## Overview
Automates inbound customer support triage by receiving customer messages via webhook, classifying intent with **Groq**, and appending structured ticket records into category-specific **Google Sheets** tabs for tracking and reporting.

## Workflow Architecture
`Webhook (POST)` → `Groq Chat Model` (`Billing`, `Technical`, `Feature Request`, `General Inquiry`) → `Switch` → `Google Sheets (Append Row)`

## Key Nodes & Stack
Webhook, Groq Chat Model (`llama-3.1-8b-instant` / `llama-3.3-70b-versatile`), Switch (4 category routes + optional fallback), Google Sheets, JSON expressions.

## Verification
Tested with sample JSON `POST` payloads to confirm classification output, conditional routing, and row logging in Google Sheets.

![Support Ticket Classifier canvas](./screenshot.png)
