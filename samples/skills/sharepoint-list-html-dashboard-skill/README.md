# SharePoint List HTML Dashboard Builder: skill

The dashboard builder packaged as a reusable **skill**: a `SKILL.md` file with a name, a description and instructions that an agent loads when a request matches. Instead of pasting a prompt each time, you install the skill once. It then runs whenever someone asks for something like *"create a dashboard from this list."*

| | |
|---|---|
| **Tools** | Microsoft Copilot (agent skills) |
| **Activity type** | Content synthesis |
| **Audience** | List owners and site members: no coding needed |
| **Skill name** | `live-list-dashboard` |

**[➡ Open SKILL.md](live-list-dashboard/SKILL.md)**

## What it does

It follows the same approval-gated stages as the [list Copilot prompt](../../prompts/sharepoint-list-html-dashboard-list-copilot/). It isn't bound by the 4,000-character limit, so the instructions are fuller:

- Separate core rules, with an explicit **Wait for approval** at the end of every stage
- Defined inputs (target list, the Stage 5 approval, optional branding)
- A publishing fallback: **Site Pages** first, then **Documents** if that fails, and it reports the actual destination
- A defined output format for each stage

## Triggers

The skill activates on requests such as:

- "Create a dashboard from this list"
- "Build a live SharePoint dashboard"
- "Publish a list dashboard to Site Pages"

## How to install

1. Copy the [`live-list-dashboard/`](live-list-dashboard/) folder, keeping `SKILL.md` inside a folder of the same name.
2. Zip the folder if your tool expects a zip upload.
3. Add it wherever your Copilot environment accepts skills.

## Screenshots

See [`assets/`](assets/).
