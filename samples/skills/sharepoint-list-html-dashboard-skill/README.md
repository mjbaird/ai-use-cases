# SharePoint List HTML Dashboard Builder: skill

The dashboard builder packaged as a **SharePoint site skill**: a `SKILL.md` file with a name, a description and instructions. You upload it once to a site's **Site skills**, and Copilot on that site uses it whenever someone asks for something like *"create a dashboard from this list."* Nobody has to paste a prompt.

| | |
|---|---|
| **Tools** | Copilot in SharePoint (site skills) |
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

1. Download [`live-list-dashboard/SKILL.md`](live-list-dashboard/SKILL.md). Use the **Download raw file** button on GitHub.
2. In SharePoint, open the site that holds your list and go to **Site skills**.
3. Select **Create or upload**.
4. Drag in `SKILL.md`, or a `.zip` of the `live-list-dashboard` folder, and select **Upload**. The name and description fill in automatically from the file.

   ![The Upload a skill dialog in SharePoint Site skills](assets/upload-skill-dialog.png)

5. The skill appears in the Site skills list as `live-list-dashboard`.

## How to run it

1. Open a list on the same site and select **Copilot**.
2. Type `/` in the Copilot box and choose **Skills**. `/live-list-dashboard` is listed under **Site Skills**.
3. Pick it and send. You can also ask in plain words, for example *"create a dashboard from this list."* The trigger phrases in the skill's description help Copilot match a request like that to the skill.

![Copilot in a SharePoint list, showing /live-list-dashboard under Site Skills](assets/run-skill-from-list-copilot.webp)
