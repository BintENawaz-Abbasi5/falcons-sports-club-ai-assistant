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

## Task 2 - AI Answer + Error Logging

### What changed
- User question + facts from Google Sheets are sent to Gemini (free LLM API).
- Prompt says: Answer ONLY from the given facts.
- If answer is not in facts, return: "I don't know"

### Structured Output
LLM returns only JSON in this exact shape:
{"answer": "...", "confidence": "high | medium | low"}

A Code node validates this JSON before it is used.
If JSON is invalid, workflow uses fallback: "I don't know"

### Error Handling
- If Gemini API call fails (wrong key, no internet, server down), the Error Branch runs.
- Error is logged in Google Sheets > ErrorLogs tab.
- ErrorLogs columns: Timestamp | Question | Error
- Example: Timestamp = $now, Question = user question, Error = error message

### Files
- My workflow.json = updated n8n workflow (Task 2)
- README.md = this file
## Workflow Screenshot
![Workflow Screenshot](screenshot.png)

## Tools Used
- n8n
- Google Sheets
- n8n Form

# Falcons Sports Club - AI Assistant

This is an AI Assistant for Falcons Sports Club made with n8n.
It answers questions only from the club facts sheet.

## Today's Fix - 15 Dec 2026

Supervisor ne 2 problems bataye the, dono fix kar diye hain:

### 1. Criterion 1 - Gemini URL Fix
Pehle HTTP Request node ka URL broken tha, is liye Gemini chalta hi nahi tha.
Ab URL fix kar diya hai:

https://generativelanguage.googleapis.com/v1beta/models/gemini-2.0-flash:generateContent

Ab Gemini sahi se chalta hai aur JSON me answer + confidence return karta hai.

### 2. Criterion 2 - I don't know Fix
Pehle Code node me keyword match na hone par ye jawab aata tha:
Sorry, I could not find this in Falcons Sports Club info...

Ab us line ko badal diya hai. Ab jab question facts me nahi hota to jawab aata hai:
I don't know

## Workflow

Form Trigger -> Edit Fields -> HTTP Request (Gemini) -> Code -> Respond to Webhook

## Test Result

**Question 1:** What are the club timings?
**Answer:** Club timings mil gayi ✅

**Question 2:** What is the club president's favourite food?
**Answer:** I don't know ✅

## Files

- `workflow.json` - Updated n8n workflow with both fixes
- `README.md` - This file
