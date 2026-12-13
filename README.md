# Falcons Sports Club - AI Assistant

A simple n8n workflow that answers user questions about Falcons Sports Club using data from Google Sheets.

## What it does
User asks a question in a Form (e.g. "What is cricket fee?") and the workflow searches Google Sheets and returns the correct answer.

Example:
- Question: What is cricket fee?
- Answer: Rs. 3500 per month

## Workflow Nodes
1. **On form submission (n8n Form Trigger)** - Takes question from user
2. **Get row(s) in sheet (Google Sheets)** - Gets all Q&A from Google Sheet
3. **Code** - Matches user question with Sheet questions using keyword matching
4. **n8n Form Ending** - Shows the final answer to the user

## Google Sheet Structure
Sheet has 3 columns:

| Topic | Question | Answer |
| --- | --- | --- |
| Fees | What is cricket fee? | Rs. 3500 per month |
| Fees | What is swimming pool fee? | Rs. 1500 per month |
| Timing | What is swimming timing? | 6 AM to 10 PM |

## How to Import
1. Download `My workflow.json` from this repo
2. Open n8n -> Click `...` -> Import from File
3. Select `My workflow.json`
4. Connect your Google Sheets account in Google Sheets node
5. Update your Sheet ID in Google Sheets node
6. Click Publish / Activate

## How to Run
1. Open Production Form URL from "On form submission" node
2. Type your question, e.g. "What is swimming timing?"
3. Click Submit
4. You will see the answer on the next screen

## Workflow Screenshot
![Workflow Screenshot](screenshot.png)

## Tools Used
- n8n
- Google Sheets
- n8n Form
