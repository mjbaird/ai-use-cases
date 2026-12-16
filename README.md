# AI Use Cases

A collection of prompts, skills and agent instructions I have found useful in day-to-day work with AI tools. Samples are grouped by type, loosely following the layout of the [PnP Copilot Prompts](https://github.com/pnp/copilot-prompts) repo:

```
samples/
  prompts/              ← prompts you paste into a chat
  skills/               ← reusable skills (instructions + resources an agent loads)
  agent-instructions/   ← system instructions for custom agents
images/                 ← repo-level images
```

Each sample has its own folder with a `README.md` (what it's for, which tools it works with, how to use it), the prompt or instructions themselves, and an `assets/` folder for screenshots.

## Samples

### SharePoint list → HTML dashboard

Prompts for turning a SharePoint Online list into a live, self-contained HTML dashboard, each suited to a different context. Variants share the `sharepoint-list-html-dashboard-` name prefix.

| Sample | Type | Tools | Description |
|---|---|---|---|
| [Full guided builder](samples/prompts/sharepoint-list-html-dashboard-full/) | Prompt | Microsoft 365 Copilot (premium), Claude Opus | Seven-stage guided build, from connecting to the list through testing, with a complete technical reference for SharePoint's live-data pattern. |
| [List Copilot version](samples/prompts/sharepoint-list-html-dashboard-list-copilot/) | Prompt | Copilot in SharePoint lists | Compact (under 4,000 characters) version for the Copilot pane inside a list. Copilot reads the list, then builds and publishes a designed dashboard with a left-rail menu and edit links that return to the dashboard. |
| [Site skill](samples/skills/sharepoint-list-html-dashboard-skill/) | Skill | SharePoint site skills | `live-list-dashboard` skill: upload it once to a site's Site skills and Copilot runs the same approval-gated stages on request, with a publishing fallback from Site Pages to Documents. |

## Using these

- Prompts are plain text. Copy them from each `prompt.md` (GitHub's copy button on the code block works well).
- Placeholders like `{SITE_URL}` are filled in by the AI during the conversation, not by you, unless a README says otherwise.
- Never paste passwords, tokens or sensitive data into a prompt.

## License

[MIT](LICENSE)
