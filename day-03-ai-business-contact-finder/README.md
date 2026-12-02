# AI Business Contact Finder

An n8n workflow that researches businesses, finds likely official websites, extracts publicly listed contact details, and writes structured results back to Google Sheets.

## What the workflow does

1. **Schedule Trigger** starts the workflow daily at **13:25 (1:25 p.m.)**, using the timezone configured for the n8n workflow or instance.
2. **Get row(s) in sheet** reads business records from Google Sheets.
3. **Loop Over Items** processes the businesses one at a time.
4. **HTTP Request** sends each business name and state to the Serper search API to find an official website.
5. **Edit Fields** selects a likely official website and carries forward the business name and row number.
6. **If** checks whether a website was found. If not, the workflow writes `No website found` to that spreadsheet row.
7. **HTTP Request1** retrieves the website page as text.
8. **Code in JavaScript** strips HTML markup, extracts candidate email addresses, and prepares a limited text sample.
9. **Wait** pauses for 8 seconds before the AI extraction step.
10. **Message a model** uses Google Gemini to extract an owner/founder name (only when explicitly stated), email, phone number, address, and confidence level.
11. **Code in JavaScript1** parses the model response and applies basic checks to email format/domain and phone-number length. It labels incomplete or questionable records for review.
12. **Update row in sheet** writes the collected fields and review status to the matching Google Sheets row, then the loop continues.

## Input and output

The input Google Sheet is expected to contain at least:

- `Business Name`
- `State`
- `row_number` (the row identifier used to update the matching record)

The workflow writes or updates:

- `Website`
- `Owner Name`
- `Email`
- `Phone`
- `Address`
- `Confidence`
- `Status`

The workflow does not send emails or contact businesses. It prepares a prospect list for human review.

## Tools and services

- **n8n** — workflow automation and looping.
- **Google Sheets** — business input list and results.
- **Serper API** — search results for business websites.
- **HTTP Request** — retrieves public website content.
- **JavaScript Code nodes** — cleans page text, extracts email candidates, parses AI output, and performs basic validation.
- **Google Gemini** — structures contact details found in the supplied website content.

## Setup

1. Import `workflow.json` into n8n.
2. Create and assign credentials for Google Sheets, Serper (HTTP Header Auth), and Google Gemini.
3. Open the Google Sheets nodes and select your own spreadsheet and worksheet. The public export uses a placeholder spreadsheet ID; replace it with your own.
4. Confirm that the input sheet has the expected column names and a usable `row_number` value for each record.
5. Check the workflow timezone and schedule before enabling it.
6. Test with a small number of records and inspect the resulting rows before using a larger list.

**Important:** The exported workflow is saved as inactive (`active: false`). It will not run on the schedule until you activate it in n8n.

## Credentials and privacy

The public workflow export contains credential references by name only; it does not include API keys or OAuth tokens. Configure credentials inside n8n's credential manager. Never commit API keys, OAuth tokens, private webhook URLs, or other secrets to GitHub.

The spreadsheet ID has been replaced with a placeholder in this public copy. Replace `REPLACE_WITH_YOUR_GOOGLE_SHEET_ID` in both Google Sheets nodes after importing.

Only use publicly available business contact information, follow applicable privacy and anti-spam requirements, and review records before outreach.

## Limitations and review notes

- Search results can select an incorrect website, especially for businesses with similar names. Confirm the website before relying on extracted details.
- Some websites block automated requests, render content with JavaScript, or expose contact details in images or scripts that this simple extraction step may not read.
- The email and phone checks are basic format checks, not proof that an address or number is active or belongs to the business.
- Gemini can misread page content. Treat owner names and all extracted details as unverified until checked against the source website.
- The workflow currently writes `No website found` when the search result does not produce a website. Other request or model errors may still require manual review.
- The schedule time depends on the timezone configured in n8n.

## Project files

- `workflow.json` — sanitized n8n workflow export.

## Screenshots

Add screenshots of the n8n workflow and a sample Google Sheets result. Hide personal information, API keys, tokens, and other private details before uploading.

## Project status

Portfolio project / workflow demonstration. The automation supports business research and lead-list preparation; it does not automatically send outreach messages.
