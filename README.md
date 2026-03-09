# AI Inventory Monitoring Agent

An AI-powered automation workflow that monitors inventory levels and automatically sends alerts when stock falls below defined thresholds.

Built using n8n workflow automation and a large language model (Google Gemini) to generate intelligent alert messages.

---

## Features

- Automated weekly inventory monitoring
- Data retrieval from Google Sheets
- Low-stock detection logic
- AI-generated alert summaries
- Automated Gmail notifications

---

## Workflow Architecture

Schedule Trigger  
→ Retrieve Inventory Data (Google Sheets)  
→ Filter Low Stock Items  
→ Aggregate Inventory Data  
→ AI Agent (Gemini LLM)  
→ Send Alert via Gmail

---

## Tech Stack

- n8n automation platform
- Google Sheets API
- Google Gemini LLM
- JSON workflow automation
- Gmail API

---

## Example Use Case

Businesses often track inventory in spreadsheets.  
This workflow automatically monitors stock levels and sends alerts when items fall below reorder thresholds.

Example output:

⚠️ Low Stock Alert  
- Resistance Bands: 3 left (need 10). Recommend reordering from Supplier A.

---

## Setup Instructions

1. Import the workflow JSON into n8n.
2. Connect your credentials for:
   - Google Sheets
   - Gmail
   - Gemini API
3. Replace placeholder values for:
   - Google Sheet ID
   - Email recipient
4. Activate the workflow.

---

## File

inventory-agent.json

---

## Security

All credentials and identifiers have been removed from this repository.
