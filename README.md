# NodeSmith — prompt → n8n workflow

Describe an automation in plain language. NodeSmith writes an n8n workflow JSON you can import, and draws the diagram on the canvas.

**[Open the live app](https://mkprimestudio.github.io/nodesmith/)** — no install, no account, runs entirely in the browser.

![NodeSmith](screenshot.png)

## Two modes

| Mode | Needs | What it does |
| --- | --- | --- |
| **Templates** (default) | nothing | Matches your prompt (English or Arabic) against built-in automation patterns and fills in a complete workflow. |
| **Gemini** | your own Google AI Studio key | Sends your prompt to Gemini with an n8n schema guide and returns a workflow for anything you describe. |

Gemini mode has not been run against a live key here, so treat its output as the least tested path — it goes through the same structural checks, and nothing more.

## About the Gemini key

- Your prompt is sent to Google's Gemini API with your key. Usage counts against **that key's own quota and Google project**. The free tier has rate limits and can change. Nothing is billed to this project — there is no project, no server, no backend.
- The key is **not saved by default**. It is held in memory for the session and is gone when you close the tab. It is written to this browser's `localStorage` only if you tick "Keep this key in this browser" when you enter it.
- A key saved by an earlier version of this page is removed on load, and the page says so.
- "Remove" in the key dialog clears the key from memory and from `localStorage`.
- Nothing else leaves the page: no analytics, no backend, no third-party requests other than Google's API and the web font.

## Drafts, not guarantees

Every built-in template here has been imported into a stock n8n 2.50.x instance without errors, and the two If nodes were run to confirm they route to the right branch. Nothing has been run end to end, because that needs your own accounts. The output is still a draft: check the nodes, connect your credentials, then enable it.

Before you enable a generated workflow, check:

- **Nodes** — the right steps, in the right order, with the right branches.
- **Destinations** — chat IDs, spreadsheet IDs, folders, addresses, endpoints.
- **Credentials** — connect your own accounts. Generated nodes never carry credentials.

## What you get

- Workflow JSON in the shape n8n's **Import from File** expects: `name`, `nodes`, `connections`, `settings.executionOrder: v1`.
- A structural check that flags what it can see — duplicate names, connections to missing nodes, unknown node types, empty parameters. It is not a substitute for a real import.
- A diagram drawn from the same JSON, with pan, zoom and fit.
- Copy or download the `.json`, then in n8n: **Workflows → ⋯ → Import from File**.

## Built-in patterns

Daily digest → Telegram · Webhook → Google Sheets → reply · Gmail attachments → Google Drive · RSS → filter → Slack · Form → email · Error workflow → alert · plus a generic scheduled fetch.

Each pattern is a real workflow, not a sketch: it includes a trigger, connected steps, positions, and expressions where data flows between nodes. Account-specific values (Telegram chat ID, spreadsheet ID, destination address) are left empty on purpose — you connect your own accounts after import.

## Node types it knows

Core n8n nodes only, so imports work on a stock install: `scheduleTrigger`, `manualTrigger`, `webhook`, `formTrigger`, `telegramTrigger`, `gmailTrigger`, `errorTrigger`, `httpRequest`, `set`, `code`, `if`, `wait`, `gmail`, `telegram`, `slack`, `googleSheets`, `googleDrive`, `emailSend`, `rssFeedRead`, `respondToWebhook`, `noOp`.

## Run locally

```bash
# any static server works
python3 -m http.server 8080
# then open http://localhost:8080
```

## Deep links

`#p=<url-encoded prompt>` pre-fills the prompt, and `&auto=1` generates on load. Useful for sharing an example.

## License

MIT — see [LICENSE](LICENSE).

Built by [MK Prime Studio](https://github.com/mkprimestudio).
