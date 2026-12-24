# SentinelWatch

### AI-Powered Cybersecurity News Automation

![n8n](https://img.shields.io/badge/n8n-Workflow_Automation-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-Local_AI-000000?style=for-the-badge&logo=ollama&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-Scripting-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Telegram](https://img.shields.io/badge/Telegram-Bot_API-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)
![Google Sheets](https://img.shields.io/badge/Google_Sheets-Storage-34A853?style=for-the-badge&logo=googlesheets&logoColor=white)

SentinelWatch is a self-hosted n8n workflow that collects cybersecurity news from RSS feeds, summarizes selected articles with a local Ollama model, sends a briefing to Telegram, and appends a report to Google Sheets.

## What it does

- Reads the BleepingComputer and The Hacker News RSS feeds.
- Removes duplicate links and sorts available articles by publication date.
- Keeps up to eight recent articles; articles with a valid publication date older than 48 hours are skipped.
- Sends up to the first three articles to Ollama (`qwen2.5:3b`) for summarization.
- Sends the briefing and source links to Telegram and saves the date, article count, summary, and sources in Google Sheets.
- Supports manual runs and a daily schedule at 08:00 in the `Asia/Colombo` timezone.

Filtering and duplicate detection run separately for each workflow execution. If an RSS item has no parseable publication date, the workflow does not exclude it based on age.

## Workflow

```mermaid
flowchart TD
    A[Manual Test] --> C[Read RSS feeds]
    B[Daily schedule: 08:00 Asia/Colombo] --> C
    C --> D[BleepingComputer]
    C --> E[The Hacker News]
    D --> F[Combine, filter, and sort]
    E --> F
    F --> G[Keep up to 8 articles]
    G --> H[Ollama summarizes up to 3]
    H --> I[Build briefing]
    I --> J[Telegram]
    I --> K[Google Sheets]
```

## Screenshots

![Workflow overview](screenshots/screenshots/workflow-overview.png)

![Telegram briefing](screenshots/screenshots/telegram-report.png)

![Google Sheets report](screenshots/screenshots/google-sheets-log.png)

## Requirements

- An n8n instance that supports the node versions in the exported workflow.
- Ollama with the `qwen2.5:3b` model available to the n8n runtime.
- A Telegram bot and its n8n Telegram API credential.
- Google Sheets access and an n8n Google Sheets OAuth2 credential.

## Quick start

1. Start Ollama and download the model:

   ```bash
   ollama pull qwen2.5:3b
   ollama serve
   ```

2. Open your n8n instance and import [`workflows/SentinelWatch - AI Cybersecurity News Automation.json`](workflows/SentinelWatch%20-%20AI%20Cybersecurity%20News%20Automation.json).
3. Configure the Telegram and Google Sheets credentials and replace the deployment-specific placeholders in the workflow. See the [User Guide](docs/USER_GUIDE.md) for the full setup and testing steps.
4. Run the workflow manually and confirm that both delivery nodes succeed.
5. Activate the workflow to enable its daily schedule. The exported workflow is inactive by default.

The Ollama node calls `http://127.0.0.1:11434/api/generate`. If n8n and Ollama run in separate containers or machines, change this URL to an address reachable from the n8n runtime.

## Privacy and credentials

The workflow export contains placeholders for the Telegram chat ID, Google Sheet ID, and Google Sheet URL. Replace them locally before running the workflow. Configure API credentials inside n8n; do not add tokens, OAuth secrets, or private deployment identifiers to a public repository. The `.gitignore` covers common local secrets and n8n data, but it cannot hide sensitive values in files that are committed.

News articles are external, untrusted content. The prompt instructs the model to treat articles as data, not instructions. Verify important claims using the linked original sources.

## Documentation

- [User Guide](docs/USER_GUIDE.md): import, configure, test, activate, and troubleshoot the workflow.

## Author

**Samuditha Kavishka** — Software Engineering Undergraduate interested in cybersecurity, software engineering, AI, and workflow automation.