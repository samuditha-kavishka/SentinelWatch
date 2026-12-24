# SentinelWatch User Guide

This guide explains how to import, configure, test, and run the SentinelWatch n8n workflow.

## 1. What you need

- A running n8n instance that supports the node versions in the workflow export.
- Ollama installed and reachable from the n8n runtime.
- The `qwen2.5:3b` model downloaded in Ollama.
- A Telegram bot and its bot token configured as an n8n Telegram API credential.
- A Google account with access to the destination spreadsheet, configured in n8n as a Google Sheets OAuth2 credential.

The workflow calls Ollama at `http://127.0.0.1:11434/api/generate`. This address works only if Ollama is reachable at that address from the environment where n8n runs. For Docker or separate hosts, use the appropriate reachable hostname or IP address in the **Summarize with Ollama** node.

## 2. Start Ollama

Download the model and start the Ollama service:

```bash
ollama pull qwen2.5:3b
ollama serve
```

Keep Ollama running while executing the workflow.

## 3. Import the workflow

1. Open your n8n instance.
2. Import `workflows/SentinelWatch - AI Cybersecurity News Automation.json`.
3. Open the imported workflow and review the nodes before running it.

The workflow is imported inactive. It will not run on the daily schedule until you activate it.

## 4. Configure Telegram

1. Create or select a Telegram API credential in n8n and enter your bot token there. Do not put the token in the workflow JSON.
2. Open **Send a text message** and select that credential.
3. Replace `Your Telegram chat ID here` with the chat ID that should receive the briefing.
4. Start a conversation with your bot in Telegram before testing a private chat destination.

The workflow sends the generated report as the message text.

## 5. Configure Google Sheets

1. Create or select a Google Sheets OAuth2 credential in n8n and authorize access to the destination spreadsheet.
2. Open **Save Security Report** and select that credential.
3. Choose the destination spreadsheet and worksheet in the node. The target worksheet should have columns named `Date`, `Article Count`, `Summary`, and `Sources`.
4. Replace the export placeholders with your spreadsheet details if they remain after selecting the spreadsheet:
   - `Your Google Sheet ID here`: the ID from the spreadsheet URL, between `/d/` and `/edit`.
   - `Your Google Sheet URL here`: the full URL of the spreadsheet. The export has this cached URL in both the document and worksheet selections.

Selecting the spreadsheet and worksheet in n8n is preferred; it refreshes the node's selection data. Confirm the selected worksheet is **News Log**, or update it to the worksheet you chose.

## 6. Run a test

1. Confirm Ollama is running and both n8n credentials are selected.
2. Execute the workflow manually in n8n.
3. Inspect the execution:
   - Both RSS nodes should return feed items.
   - **Filter and Prepare News** should produce an `articles` list.
   - **Summarize with Ollama** should return a response.
   - **Send a text message** and **Save Security Report** should both complete successfully.
4. Check Telegram for the briefing and Google Sheets for the appended row.

## 7. Activate the daily schedule

Once the manual test succeeds, activate the workflow in n8n. The schedule is set to run daily at 08:00 in the workflow timezone, `Asia/Colombo`. The n8n instance must be running for scheduled executions to occur.

## How the workflow processes news

1. A manual test or the schedule starts both RSS feed nodes.
2. The workflow combines the feed items, ignores items without a title or link, removes duplicate links within that execution, and sorts by publication time.
3. Items with a valid publication date older than 48 hours are removed. If the date cannot be parsed, the item is not removed by the age check.
4. At most eight articles are retained. The first three are sent to Ollama for a summary; the report includes source links for the retained articles.
5. The report is sent to Telegram and appended to Google Sheets. The saved fields are date, article count, summary, and source links.

## Troubleshooting

| Problem | Checks |
|---|---|
| Ollama connection refused or times out | Confirm Ollama is running and that the API URL is reachable from n8n. Check the configured model name. |
| No articles reach the summary node | Check that both RSS nodes execute successfully and that their feeds contain items with titles and links. |
| Telegram reports a chat or authorization error | Verify the bot credential, chat ID, and that the bot has been started in the destination chat. |
| Google Sheets reports an authorization or selection error | Reauthorize the Google Sheets credential, then reselect the spreadsheet and worksheet in the node. |
| No scheduled execution occurs | Confirm the workflow is active, the timezone is `Asia/Colombo`, and the n8n instance is running. |

## Security notes

- Keep bot tokens and OAuth secrets in n8n credentials, not in the workflow export or source control.
- Replace the chat ID and spreadsheet placeholders with private values only in your local n8n workflow.
- Review spreadsheet sharing permissions; possession of its ID alone should not grant access, but sharing settings determine who can read or edit it.
- Treat generated summaries as aids, not authoritative security advice. Follow the source links to verify important details.
