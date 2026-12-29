<div align="center">

<img src="banner.png" alt="NodeSmith: a plain prompt in, an importable n8n workflow out" width="1200">

<h1>Describe your automation. Get an n8n workflow.</h1>

<p>
  <a href="https://mkprimestudio.github.io/nodesmith/"><img src="https://img.shields.io/badge/live%20demo-open-8B5CF6?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Open the live demo"></a>
  <a href="https://github.com/mkprimestudio/nodesmith"><img src="https://img.shields.io/badge/source-GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="Source on GitHub"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-22C55E?style=for-the-badge" alt="License: MIT"></a>
</p>

</div>

NodeSmith turns a plain-language prompt into a complete n8n workflow JSON, with the diagram drawn on the canvas as you go.
It runs entirely in the browser, English or Arabic, with no account and no backend. Copy the JSON or download the file, then import it into n8n.

Two ways to get a workflow, and the difference matters:

- **Templates** (default, no key, works offline): matches your prompt against built-in automation patterns and fills in a complete workflow. This is the tested path.
- **Gemini** (your own Google AI Studio key): for anything outside those patterns. It has not been run against a live key here, so treat its output as the least tested path.

If nothing matches, you get a general scheduled-fetch starter and the page says so — it does not pretend to have understood you.

![NodeSmith: a prompt on the left, the generated workflow on the canvas](screenshot.png)

## Example

Prompt: `When a lead submits my form, add the row to Google Sheets and reply OK`

What comes back: the pattern **Webhook → Google Sheets → reply**, four connected nodes — `New lead (webhook)` → `Pick the fields` (Set) → `Append to Google Sheets` → `Reply 200 OK` (Respond to Webhook) — plus the JSON with positions, connections and the expressions that carry the form fields into the sheet. "All import checks passed" at the bottom of the canvas.

What you still do after import: pick the spreadsheet and sheet name, connect your Google Sheets credentials, and send a test POST to the webhook path. Those three are the parts no generator can do for you.

## Quick start

1. Type what you want to happen, or click one of the examples.
2. Press **Generate workflow**. The diagram and the JSON appear together.
3. Copy or download the JSON, then in n8n: **Workflows → ⋯ → Import from File**.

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

## About the Gemini key

- Your prompt is sent to Google's Gemini API with your key, and usage counts against that key's own quota and Google project. Nothing is billed to this project: there is no project, no server, no backend.
- The key is not saved by default. It is held in memory for the session and is gone when you close the tab.
- If you tick "Keep this key in this browser", it is written to `localStorage` for this origin. That origin is `mkprimestudio.github.io`, which serves other projects too, and any script running on it can read what is stored there. Leave the box unticked unless you are comfortable with that.
- "Remove" in the key dialog clears the key from memory and from `localStorage`.
- Nothing else leaves the page: no analytics, no backend, no third-party requests other than Google's API and the web font.

## Drafts, not guarantees

Every built-in template here has been imported into a stock n8n 2.50.x instance without errors, and the two If nodes were run to confirm they route to the right branch. Nothing has been run end to end, because that needs your own accounts.

The structural check is structural only: it flags duplicate names, connections to missing nodes, unknown node types and empty parameters. It does not validate a node's parameters against that node's schema, and it does not run anything.

Before you enable a generated workflow, check:

- **Nodes**: the right steps, in the right order, with the right branches.
- **Destinations**: chat IDs, spreadsheet IDs, folders, addresses, endpoints.
- **Credentials**: connect your own accounts. Generated nodes never carry credentials.

## What you get

- Workflow JSON in the shape n8n's **Import from File** expects: `name`, `nodes`, `connections`, `settings.executionOrder: v1`.
- A structural check that flags what it can see: duplicate names, connections to missing nodes, unknown node types, empty parameters. It is not a substitute for a real import.
- A diagram drawn from the same JSON, with pan, zoom and fit.
- In n8n: **Workflows → ⋯ → Import from File**.

## What it doesn't do

- It does not run the workflow, and it cannot test one for you: that needs your credentials and your n8n instance.
- It does not install nodes. It sticks to core n8n nodes so the import works on a stock install.
- It does not fill in account-specific values, and it never stores credentials.

## Built-in patterns

Daily digest to Telegram · Webhook to Google Sheets with a reply · Gmail attachments to Google Drive · RSS filtered to Slack · Form to email · Error workflow to an alert · plus a generic scheduled fetch.

Each pattern is a real workflow, not a sketch: it includes a trigger, connected steps, positions, and expressions where data flows between nodes. Account-specific values (Telegram chat ID, spreadsheet ID, destination address) are left empty on purpose, because you connect your own accounts after import.

## Node types it knows

Core n8n nodes only, so imports work on a stock install. This is the set tested against n8n 2.50.x; if a future n8n release renames one, the import check says so instead of failing silently: `scheduleTrigger`, `manualTrigger`, `webhook`, `formTrigger`, `telegramTrigger`, `gmailTrigger`, `errorTrigger`, `httpRequest`, `set`, `code`, `if`, `wait`, `gmail`, `telegram`, `slack`, `googleSheets`, `googleDrive`, `emailSend`, `rssFeedRead`, `respondToWebhook`, `noOp`.

## Deep links

`#p=` pre-fills the prompt, and `&auto=1` generates on load. Useful for sharing an example.

## License

MIT, see [`LICENSE`](LICENSE).

Built by [MK Prime Studio](https://github.com/mkprimestudio). More open-source apps at [piclabs.app/apps](https://piclabs.app/apps/).
