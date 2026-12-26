<div align="center">

<img src="banner.png" alt="NodeSmith: a plain prompt in, an importable n8n workflow out" width="1200">

<h1>Describe the automation. Get an n8n workflow you can import.</h1>

<p>
  <a href="https://mkprimestudio.github.io/nodesmith/"><img src="https://img.shields.io/badge/live%20demo-open-8B5CF6?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Open the live demo"></a>
  <a href="https://github.com/mkprimestudio/nodesmith"><img src="https://img.shields.io/badge/source-GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="Source on GitHub"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-22C55E?style=for-the-badge" alt="License: MIT"></a>
</p>

</div>

NodeSmith turns a plain-language prompt into a complete n8n workflow JSON, with the diagram drawn on the canvas as you go.
It runs entirely in the browser, English or Arabic, with no account and no backend. Copy the JSON or download the file, then import it into n8n.

![NodeSmith: a prompt on the left, the generated workflow on the canvas](screenshot.png)

## Who it's for

- People who know what they want automated but not which n8n nodes to wire together: a daily digest to Telegram, a webhook that logs to Google Sheets, a form that emails someone.
- Anyone starting from a blank n8n canvas who would rather edit a working workflow than build one node by node.
- Agencies and freelancers who rebuild the same few automations for every client.

## How to run

```bash
# any static server works
python3 -m http.server 8080
# then open http://localhost:8080
```

No build step and no dependencies. Opening `index.html` directly from disk also works, but the browser blocks the Gemini call from a `file://` page, so use a local server if you want that mode.

## Two modes

| Mode | Needs | What it does |
| --- | --- | --- |
| **Templates** (default) | nothing | Matches your prompt (English or Arabic) against built-in automation patterns and fills in a complete workflow. |
| **Gemini** | your own Google AI Studio key | Sends your prompt to Gemini with an n8n schema guide and returns a workflow for anything you describe. |

Gemini mode has not been run against a live key here, so treat its output as the least tested path. It goes through the same structural checks, and nothing more.

### About the Gemini key

- Your prompt is sent to Google's Gemini API with your key, and usage counts against that key's own quota and Google project. Nothing is billed to this project: there is no project, no server, no backend.
- The key is not saved by default. It is held in memory for the session and is gone when you close the tab. It is written to this browser's `localStorage` only if you tick "Keep this key in this browser".
- "Remove" in the key dialog clears the key from memory and from `localStorage`.
- Nothing else leaves the page: no analytics, no backend, no third-party requests other than Google's API and the web font.

## Drafts, not guarantees

Every built-in template here has been imported into a stock n8n 2.50.x instance without errors, and the two If nodes were run to confirm they route to the right branch. Nothing has been run end to end, because that needs your own accounts.

Before you enable a generated workflow, check:

- **Nodes**: the right steps, in the right order, with the right branches.
- **Destinations**: chat IDs, spreadsheet IDs, folders, addresses, endpoints.
- **Credentials**: connect your own accounts. Generated nodes never carry credentials.

## What you get

- Workflow JSON in the shape n8n's **Import from File** expects: `name`, `nodes`, `connections`, `settings.executionOrder: v1`.
- A structural check that flags what it can see: duplicate names, connections to missing nodes, unknown node types, empty parameters. It is not a substitute for a real import.
- A diagram drawn from the same JSON, with pan, zoom and fit.
- In n8n: **Workflows → ⋯ → Import from File**.

## Built-in patterns

Daily digest to Telegram · Webhook to Google Sheets with a reply · Gmail attachments to Google Drive · RSS filtered to Slack · Form to email · Error workflow to an alert · plus a generic scheduled fetch.

Each pattern is a real workflow, not a sketch: it includes a trigger, connected steps, positions, and expressions where data flows between nodes. Account-specific values (Telegram chat ID, spreadsheet ID, destination address) are left empty on purpose, because you connect your own accounts after import.

## Node types it knows

Core n8n nodes only, so imports work on a stock install: `scheduleTrigger`, `manualTrigger`, `webhook`, `formTrigger`, `telegramTrigger`, `gmailTrigger`, `errorTrigger`, `httpRequest`, `set`, `code`, `if`, `wait`, `gmail`, `telegram`, `slack`, `googleSheets`, `googleDrive`, `emailSend`, `rssFeedRead`, `respondToWebhook`, `noOp`.

## License

MIT, see [`LICENSE`](LICENSE).
