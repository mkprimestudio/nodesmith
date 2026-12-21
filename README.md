# NodeSmith — prompt → n8n workflow

Describe an automation in plain language. NodeSmith writes a complete **n8n workflow JSON** you can import, and draws the diagram on the canvas.

**[Open the live app](https://mkprimestudio.github.io/nodesmith/)** — no install, no account, runs entirely in the browser.

![NodeSmith](screenshot.png)

## Two modes

| Mode | Needs | What it does |
| --- | --- | --- |
| **Templates** | nothing | Matches your prompt (English or Arabic) against built-in automation patterns and fills in a complete, importable workflow. |
| **Gemini** | a free Google AI Studio key | Sends your prompt to Gemini with an n8n schema guide and returns a workflow for anything you describe. The key stays in your browser's localStorage and goes only to Google. |

## What you get

- Valid n8n workflow JSON: `name`, `nodes`, `connections`, `settings.executionOrder: v1` — the shape n8n's **Import from File** expects.
- An import check that lists structural problems (missing targets, duplicate names, unknown node types, empty parameters) before you import.
- A diagram drawn from the same JSON, with pan, zoom and fit.
- Copy or download the `.json`, then in n8n: **Workflows → ⋯ → Import from File**.

## Built-in patterns

Daily digest → Telegram · Webhook → Google Sheets → reply · Gmail attachments → Google Drive · RSS → filter → Slack · Form → email · Error workflow → alert · plus a generic scheduled fetch.

Each pattern is a real workflow, not a sketch: it includes a trigger, connected steps, positions, and expressions where data flows between nodes. Account-specific values (Telegram chat ID, spreadsheet ID, destination address) are left empty on purpose — you connect your own accounts after import.

## Node types it knows

Core n8n nodes only, so imports work on a stock install: `scheduleTrigger`, `manualTrigger`, `webhook`, `formTrigger`, `telegramTrigger`, `gmailTrigger`, `errorTrigger`, `httpRequest`, `set`, `code`, `if`, `wait`, `gmail`, `telegram`, `slack`, `googleSheets`, `googleDrive`, `emailSend`, `rssFeedRead`, `respondToWebhook`, `noOp`.

## Privacy

No backend, no analytics, no build step. Template mode never leaves the page. With a Gemini key, the prompt goes from your browser straight to Google's API.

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
