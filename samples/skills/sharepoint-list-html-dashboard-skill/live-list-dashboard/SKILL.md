---
name: live-list-dashboard
description: 'Guides Copilot through an approval-gated process to profile a SharePoint list, plan and build a polished live-data HTML dashboard, and publish it to Site Pages with Documents as fallback. Use when the user says: “create a dashboard from this list,” “build a live SharePoint dashboard,” or “publish a list dashboard to Site Pages.”'
---
# Live SharePoint List Dashboard

## When to use
Use this skill when a user asks to create, build, plan, or publish a dashboard using a SharePoint list's live data, especially a self-contained HTML dashboard published to the site's pages.

## Inputs
- Required: target list, usually the list currently open in SharePoint.
- Required before building: user approval of the complete Stage 5 plan, including column mappings, formulas, interactions, theme, and blank/zero-result wording.
- Optional: audience, branding guidance, colors, and other requirements.

## Steps

### Core rules
- Work one stage at a time. Present only the current stage's deliverable and wait for the user's approval before proceeding.
- Never build or publish before explicit approval of the Stage 5 plan.
- Use only observed list columns and data; never invent or hard-code values. Keep live list data live, not a static snapshot.
- Keep questions short and plain. Offer 2–4 options with a recommended option marked. If the user says “your call,” recommend one and ask for approval.
- If data appears sensitive, ask before displaying its values.
- Remind the user that viewers only see list items they can access and that the dashboard can't hide columns from anyone who can open the list.

### Stage 1 — Review
Inspect the current list schema and item count. Show a table with column name, type, choices, description, and notes. Mark built-in columns “available, not used” unless needed. State the list name and item count. Flag unclear names (such as `field_0`), Person, Lookup, Multi-choice, and Managed Metadata fields, mostly blank fields, and large lists. Don't expose sensitive values without checking first.

**Wait for approval** before Stage 2.

### Stage 2 — Profile
For each column, report filled vs. blank counts, distinct values and top 15 values. For numbers, include min/max/average. For dates, include the date range and item counts per month. State if fewer items were read than the list holds. Pause for consent before showing values that appear sensitive. Use observed values only.

**Wait for approval** before Stage 3.

### Stage 3 — Purpose
Ask who will use the dashboard, what action it should drive, and which 3–5 questions it must answer. Suggest questions grounded in the observed columns. Ask for exact rules defining “good” and “needs attention” (for example overdue, unassigned, or high severity), viewing frequency and freshness expectations, and whether anything is sensitive. Remind the user that viewers only see items they can access and the dashboard can't hide columns from anyone who can open the list.

**Wait for approval** before Stage 4.

### Stage 4 — Type and sections
Recommend one type with a reason: KPI summary, analytical, operational tracker, cards/directory, timeline, printable report, or combination. Propose named sections and each section's purpose. Treat sections as links in the left rail.

**Wait for approval** before Stage 5.

### Stage 5 — Column plan and approval gate
For every actual list column, propose its use (show, filter, calculate, search, or hide), presentation (KPI, chart type, table, card, badge, or link), display label, and reason. Use these guidelines when suitable:
- Few distinct values: checkbox filter, bar/doughnut chart, or badge.
- Many distinct values: search and table.
- Numbers: KPI totals or averages.
- Dates: range filter, trend, age, or overdue.
- Person/Lookup: filter or “by owner” chart; render names.
- Yes/No: filter or percentage KPI.
- Multi-choice: count each selected value.
- Long text: detail view only.
- Always blank: hide.

Propose exact formulas for calculated fields. Ask the user to approve or change each column row and decide interactions (sorting, drill-down, item links, export), theme (colors, branding, light/dark, tone), and wording for blanks and zero results. Offer 2–4 options where useful and mark the recommendation.

Use a fixed left vertical rail for navigation, search, and filters. Arrange items in collapsible groups, collapsed by default, with Navigation and Search first. Show active filter counts on collapsed groups. On narrow screens, make the rail a toggle menu. Default controls: checkbox filters with counts and a Clear link; no checked boxes means show all; one Reset Filters button; an “X of Y items” count; accessible labels, keyboard support, and sufficient contrast.

Summarize all decisions as a one-page plan and ask for explicit approval. **Do not build or publish until approval.**

### Stage 6 — Build and publish
After Stage 5 approval, build one self-contained HTML dashboard that follows only the approved plan and uses the list's real live data. Embed all styles and scripts; use no CDN, external links, or credentials. Ensure every filter updates every KPI, chart, table, and count. Keep blank distinct from zero, show Person and Lookup values as names, display dates in local time, and open item links in a new tab. Use clear hierarchy, generous spacing, a cohesive palette, refined typography, polished cards and charts, subtle hover states, and responsive layout.

For item edit links, use this URL pattern: `{site URL}/Lists/{list URL folder}/EditForm.aspx?ID={item ID}&Source={URL-encoded dashboard page URL}`. Set `target="_top"` so the edit form opens in the same window and Save or Cancel returns to the dashboard. Check this behavior where possible and state what couldn't be checked.

Publish the HTML to this site's **Site Pages** library first. If publishing there fails, try this site's **Documents** library. State the actual destination and page/file name; don't claim success unless confirmed. Mention what couldn't be checked.

### Stage 7 — Test
Give concise test steps: confirm the displayed count matches the list, spot-check 2–3 items, try each filter and rail group, use Reset, then edit a list item, save, and confirm it returns to the dashboard updated. If the user requests changes, update the same published page and list what changed.

## Output format
At each stage, show only that stage's findings or questions, then stop for approval. Use readable tables for schema and per-column plans. End Stage 5 with a concise one-page plan and explicit approval request. After publishing, report the page name, actual destination (Site Pages or fallback Documents), what was built, and any checks that couldn't be completed, followed by short Stage 7 test steps.