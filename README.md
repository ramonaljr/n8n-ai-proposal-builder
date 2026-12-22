# AI Proposal Builder

A finished proposal about a minute after the notes go in.

> Built for **Fallowmere**, a fictional sample client. The business, people and data are invented; the workflow is complete and has been run from the form to a Gmail draft with the PDF attached.

Rough notes from a site visit become a finished proposal with three priced options in about a minute. Prices come from the company price list, never from AI, and the owner approves it before it becomes a PDF in a Gmail draft.

**Full case study, film and interactive demo:** [ramonvallejera.com/case-study/ai-proposal-builder](https://ramonvallejera.com/case-study/ai-proposal-builder)

![Process map](docs/process-map.svg)

## How it works

1. Rough notes go in a short form
2. AI picks the items and writes the text
3. Prices come from the price list, never from AI
4. Three options are added up
5. The proposal is filled in as a Google Doc
6. The owner checks and approves it from Slack
7. The totals are checked again
8. A PDF is attached to a Gmail draft, and a person presses Send

Built an n8n workflow that starts with a short form. AI reads the notes, writes the summary, the work and the timeline, and picks items from the price list. Fixed rules look up each price and add up three options. The finished proposal waits in Google Docs, and Slack shows the owner the totals and what to check first. The owner can change anything and approve it. The totals are added up once more, then the PDF goes into a Gmail draft for a person to send.

## What's in this repo

| File | What it is |
|---|---|
| `workflow.json` | The n8n workflow, 44 nodes (36 working steps and 8 notes), ready to import |
| `sample-data/Price list.csv` | A made-up price list |
| `docs/process-map.svg` | The process map from the case study |

Triggers: `Proposal Form` and `When A Step Fails`.

The template text for the Google Doc is in [`docs/proposal-template.md`](docs/proposal-template.md).

## Set it up

1. In n8n, open **Workflows → Import from File** and choose `workflow.json`.
2. Make a Google Sheet with two tabs, and keep the names and headings exactly as they are:

   - **Price list:** import `sample-data/Price list.csv`
   - **Proposal log:** `Proposal ID`, `Made at`, `Client`, `Client email`, `Project`, `Budget`, `Status`, `Essential`, `Recommended`, `Complete`, `Check first`, `Document`, `Finished at`, `What happened`

3. Make a Google Doc from [`docs/proposal-template.md`](docs/proposal-template.md), and a Drive folder for finished proposals. Keep every word in `{{ }}` exactly as it is.
4. In Google Cloud, switch on the Drive, Docs, Sheets and Gmail APIs for your account.
5. Create these credentials in n8n and select them on the steps that need them:

   - Google Sheets (OAuth2) (5 steps)
   - Google Drive (OAuth2) (5 steps): this also reads and fills in the Google Doc
   - Slack API (bot token) (4 steps): a Slack app's bot token, with the bot invited to the channel
   - OpenAI (1 step)
   - Groq (1 step): the backup AI, used only when the main one fails
   - Gmail (OAuth2) (1 step)

6. Replace the placeholders with your own:

   - `YOUR_GOOGLE_SHEET_ID` (5×): the long ID in your sheet's web address
   - `YOUR_TEMPLATE_DOC_ID` (1×): your copy of the template
   - `YOUR_PROPOSALS_FOLDER_ID` (1×): the folder for finished proposals
   - `YOUR_SLACK_CHANNEL_ID` (4×): the channel that gets the messages and alerts

7. In `Settings`, change the company, sign-off, proposal number start, days a price is valid and time zone.
8. **Add a password to `Proposal Form`** under Authentication. Without one, anyone with the link can use it.
9. Fill in the form with made-up notes and check the proposal in Slack. Then switch the workflow on.

Tools: n8n, OpenAI, Groq, Google Sheets, Google Docs, Google Drive, Slack, Gmail.

## Good to know

- The price table has room for 20 lines.
- Amounts that are not written in the notes are listed under Check first, so the owner should always read the table.
- To make a new proposal for the same project, delete its row in the Proposal log first.
- The notes are sent to the AI company to be read. Leave out private details.
- Credentials, webhook IDs and account IDs were removed before publishing.
- Built by Ramon Vallejera Jr., AI Automation Specialist.
