# SharePoint List HTML Dashboard Builder: full guided version

A long, staged prompt that walks you through building **one self-contained HTML dashboard** that reads **live data from a SharePoint Online list**. You upload the file to SharePoint and open it there. It needs no app registration, no API keys and no outside hosting.

| | |
|---|---|
| **Tools** | Microsoft 365 Copilot (premium / licensed). Also works well with Claude Opus. |
| **Activity type** | Content creation |
| **Audience** | Anyone who owns or uses a SharePoint list: no coding needed |
| **Time** | About 30–60 minutes for a first dashboard |

**[➡ Open the prompt](prompt.md)**

## What it does

The prompt turns the AI into a step-by-step guide. It won't write any HTML until you have approved a build plan:

1. **Connect to the list.** You paste the list URL. The AI gives you links that show the list's columns and item count, and you paste the results back.
2. **Profile the data** (optional, recommended). It builds a small profiler page that summarizes what your data actually looks like.
3. **Understand the purpose.** Who uses the dashboard, what decisions it supports, and what "needs attention" means.
4. **Choose the dashboard type.** For example a KPI summary, an analytical view, an operational tracker or a timeline.
5. **Decide how each column is used.** Filter, chart, table, badge or hidden, plus theming. Ends with a one-page build plan.
6. **Build.** One HTML file with embedded libraries, filters, exports and links back to list items.
7. **Set up and test.** Where to upload the file, how to check it works, and how to fix common problems.

## Why the special connection pattern?

SharePoint opens uploaded HTML in a sandboxed viewer that blocks `fetch()` calls and CDN scripts. The prompt (Part B) instead uses a **live-data manifest** declared in the page. SharePoint reads the list with the **viewer's own permissions** and injects the rows as `window.__LD_RESULTS__`. That is why the prompt forbids REST calls and CDN links and requires every library to be embedded in the file.

## How to use it

1. Have the full URL of your SharePoint list handy (from the browser address bar).
2. Paste the prompt into Copilot (or Claude) as your first message.
3. Answer one stage at a time, opening the links it gives you while signed in to SharePoint.
4. Upload the finished file to **Site Assets** on the same site as the list and open it from there.

## Tips

- Viewers need read access to **both** the HTML file and the list. The dashboard never shows items a viewer can't already see.
- A dashboard cannot hide columns from someone who can open the list. Don't rely on it for confidentiality.
- To update the dashboard, upload a file with the **same name** and choose **Replace** so existing links keep working.
- If the file downloads instead of opening, your tenant may block HTML viewing. Ask your SharePoint admin.

## Screenshots

See [`screenshots/`](screenshots/).
