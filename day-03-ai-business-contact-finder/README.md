# AI Business Contact Finder

An n8n automation that helps build a business-contact prospect list by searching for businesses, visiting their public websites, extracting contact details, and saving the results to Google Sheets.

## Problem

Finding relevant businesses and collecting publicly available contact information manually can be repetitive and time-consuming. This workflow automates much of the research and data-entry process.

## What it does

1. Starts when the workflow is run manually.
2. Reads prospect/search records from Google Sheets.
3. Iterates through the records.
4. Uses the Serper API to search Google for relevant business websites.
5. Prepares the search results and sends website requests to retrieve page content.
6. Uses JavaScript to extract and validate email/contact information from the retrieved content.
7. Uses Google Gemini to identify and structure useful business contact details.
8. Updates the corresponding Google Sheets record with the collected information.

## Tools and services

- **n8n** — workflow orchestration.
- **Google Sheets** — input list and results storage.
- **Serper API** — Google search results.
- **HTTP Request** — retrieves public website content.
- **JavaScript (Code node)** — extracts and validates information.
- **Google Gemini** — structures contact information from the collected content.

## How to run

1. Import the n8n workflow JSON into your n8n workspace.
2. Create credentials for Google Sheets, Serper, and Google Gemini.
3. Connect the Google Sheets credential and select the spreadsheet used by the workflow.
4. Add the required input records to the sheet.
5. Review the node configuration and test with a small number of records.
6. Execute the workflow manually and review the results written back to the sheet.

## Credentials and privacy

Credentials should be stored in n8n's credential manager, not hard-coded in exported workflow JSON or committed to GitHub.

Before publishing the workflow export:
- Replace any exposed API key with a placeholder and rotate the key if it has already been exposed.
- Remove private webhook URLs, tokens, and other secrets.
- Check spreadsheet IDs and other account-specific identifiers before making the repository public.
- Do not assume that a website email address is verified or that a contact is the business owner; validate important leads before outreach.

## Limitations

- The workflow currently uses a **manual trigger**; it does not run on a recurring schedule.
- Search results and website content can change, and some websites may block automated requests.
- Extracted contact information may be incomplete or inaccurate and should be reviewed before use.
- Only collect information that is publicly available and use it in accordance with applicable privacy, website, and anti-spam rules.

## Project files

- `workflow.json` — exported n8n workflow (add the sanitized export here).

## Screenshots

Add screenshots of the n8n workflow and a sample Google Sheets result here. Hide API keys, tokens, email addresses, and other private information before uploading.

## Project status

Portfolio demonstration. The workflow is designed to assist with business research and lead-list preparation; it does not automatically send outreach messages.
