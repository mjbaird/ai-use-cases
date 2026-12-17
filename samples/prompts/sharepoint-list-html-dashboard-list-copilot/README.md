# SharePoint List HTML Dashboard Builder: list Copilot version

A compact prompt (under 4,000 characters) for building a polished, live-data HTML dashboard **directly from inside a SharePoint list**, using the Copilot pane built into SharePoint. Copilot reads the list itself, so you don't paste URLs or schema. It builds the page and publishes it to the site's pages.

| | |
|---|---|
| **Tools** | Copilot in SharePoint lists (the Copilot button in the list view) |
| **Activity type** | Content synthesis |
| **Audience** | List owners and site members: no coding needed |
| **Length** | 3,995 characters (the list Copilot limit is 4,000) |

**[➡ Open the prompt](prompt.md)**

## How it differs from the full guided builder

| | [Full guided builder](../sharepoint-list-html-dashboard-full/) | This prompt |
|---|---|---|
| Where you run it | Copilot chat or Claude, outside the list | Copilot inside the list |
| Schema and data | You open REST links and paste the results | Copilot reads the list directly |
| Output | An HTML file you upload yourself | Copilot publishes the page to the site |
| Technical reference | Full live-data manifest pattern included | Left to the list Copilot |
| Extras | | Designer persona, fixed left-rail menu, edit links that return to the dashboard |

## What it does

It runs the same seven approval-gated stages as the full version, compressed:

1. **Review.** A column table with flags for unclear names and complex column types.
2. **Profile.** Filled versus blank counts, top values, number and date ranges.
3. **Purpose.** Audience, actions, key questions, and "good" versus "needs attention" rules.
4. **Type.** The dashboard type and its sections, which become links in the left rail.
5. **Plan.** How each column is used, plus theming and the left-rail menu. You approve this before anything is built.
6. **Build and publish.** A self-contained HTML page with edit links that return to the dashboard after Save or Cancel.
7. **Test.** Counts, spot checks, filters, and the edit round trip.

## How to use it

1. Open the SharePoint list in your browser.
2. Open Copilot: select **Copilot** in the list toolbar, or the Copilot button in the bottom-right corner.
3. Paste the prompt and send it.
4. Approve each stage before Copilot moves on.

![The prompt pasted into Copilot in a SharePoint list](assets/prompt-in-list-copilot.webp)

## Tips

- Viewers only see items they already have permission to read. The dashboard cannot hide columns from someone who can open the list.
- If you edit the prompt, keep it under 4,000 characters or the list Copilot won't accept it.
