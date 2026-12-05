# Starter prompts for Rice

Copy a prompt into your favorite AI once Rice is connected, and replace the [brackets] with your own details. Anything that would change your data shows you a preview or waits for your OK first. Closing a deal and changes to a deal's amount or close date made by an AI always wait for you to approve them in Rice.

These prompts assume Rice is connected. In ChatGPT, Rice lists a slightly different tool set (the 29 core tools plus delete, restore and list-deleted; no `get_workspace_status`, `discover_tools` or `enable_tools`). Billing, leads, imports and Salesforce are done in another assistant or the admin console, so prompt 1 and the Salesforce, import and duplicate prompts need an assistant other than ChatGPT.

19 prompts. Source of truth: `starter-prompts.json` (fields: category, title, prompt, tools, changes_data, note). Docs: https://ricecrm.ai/docs


## Get started

### 1. See where my workspace stands

```text
What's in my Rice workspace? Show my plan, how many records I have against the free limit, and what I should do first.
```

- Uses: `get_workspace_status`
- Changes data: no. Read-only.

### 2. Look up a person or company

```text
Find [person or company] in Rice and show me everything: contact details, open deals, and the last few interactions.
```

- Uses: `search_records`, `get_contact`, `get_account`, `list_opportunities`, `list_activities`
- Changes data: no. Read-only.

### 3. Add a contact without making a duplicate

```text
Add [name], [title] at [company], [email] to my CRM. Check for duplicates first and tell me what you found before you create anything.
```

- Uses: `search_records`, `create_account`, `create_contact`
- Changes data: yes, after your OK. Searches first. Creates the contact (and the company only if it is new).


## Meetings and follow-up

### 4. Turn call notes into records

```text
Here are my notes from a call with [company]: [paste notes]. Show me what you would save (people, company, deal, amounts, dates) and ask me about anything unclear. Don't save until I say yes.
```

- Uses: `submit_source`, `commit_extraction`
- Changes data: yes, after your OK. Preview first. Amounts and close dates from an AI wait in Rice for your approval.

### 5. Log a call and set a reminder

```text
Log a 30 minute call with [person] today: [one-line summary]. Then remind me to send the proposal on Friday.
```

- Uses: `search_records`, `log_activity`, `create_task`
- Changes data: yes, after your OK. Writes one timeline entry and one task.

### 6. What's on my plate today

```text
What's due today and what's overdue? Group it by deal.
```

- Uses: `whats_due_today`, `list_tasks`
- Changes data: no. Read-only.

### 7. Catch me up on a customer

```text
Summarize what's happened with [company] in the last 30 days and suggest the next step.
```

- Uses: `search_records`, `list_activities`, `list_tasks`, `get_opportunity`
- Changes data: no. Read-only.


## Pipeline

### 8. Weekly pipeline review

```text
Review my pipeline. What changed this week, and which three deals need my attention first? Give me one next action for each.
```

- Uses: `pipeline_report`, `deal_attention_report`, `aggregate_opportunities`
- Changes data: no. Read-only. Shows a report card, then a short summary.

### 9. Everything in one stage

```text
Show every open deal in [stage name] with the account, amount, close date, days in stage and next step.
```

- Uses: `list_pipelines`, `deals_by_stage_report`
- Changes data: no. Read-only.

### 10. Deals with no next step

```text
Which open deals have no next step, or no activity in the last 3 weeks? List them with the owner and what I should do.
```

- Uses: `list_opportunities`, `deal_attention_report`
- Changes data: no. Read-only.

### 11. Who sold the most

```text
Who closed the most revenue last quarter? Show it by rep, and compare with the quarter before.
```

- Uses: `aggregate_opportunities`, `rep_ranking_report`
- Changes data: no. Read-only. Totals come from one exact aggregation, not from adding up rows.


## Forecast

### 12. Forecast and quota

```text
What's my forecast for this quarter? Show commit, best case and pipeline separately, and how far I am from quota.
```

- Uses: `forecast_report`, `get_quota`
- Changes data: no. Read-only.

### 13. Save my quota

```text
My [quarter, for example Q4 2026] quota is [amount]. Save it and show me how I'm pacing against it.
```

- Uses: `set_quota`, `forecast_report`
- Changes data: yes, after your OK. Saves a quota only because you stated it.

### 14. What changed since last week

```text
What changed in the forecast since last week? Show deals pulled in, slipped out, and any amount or category changes.
```

- Uses: `forecast_changes_report`
- Changes data: no. Read-only.


## Coaching

### 15. Coach me on a deal

```text
How's the [deal or company] deal going, and what should I do next?
```

- Uses: `search_opportunities`, `get_opportunity`, `get_opportunity_coaching`
- Changes data: no. Read-only. Coaching is based on how your own won deals progressed; with little history it says so.


## Salesforce and imports

### 16. See my Salesforce deals in Rice

```text
I'm moving from Salesforce. Connect Rice to my Salesforce so I can see my deals in Rice, read-only. Give me the link and tell me what happens next.
```

- Uses: `get_workspace_status`, `connect_salesforce`
- Changes data: no. Gives you a sign-in link. Rice only reads Salesforce and never writes to it.

### 17. Import a CSV safely

```text
Import this CSV of [accounts, contacts or deals] (from Apollo, Clay, ZoomInfo or anywhere). Show me the preview, what matches and what's new, before you save anything.
```

- Uses: `list_import_targets`, `start_import`, `commit_import`
- Changes data: yes, after your OK. Preview first, then saves only after you agree. An import can be undone.


## Clean up

### 18. Find duplicates

```text
Find duplicate [accounts, contacts or leads] in my CRM. Show me the groups worth merging and which record you'd keep. Don't merge anything yet.
```

- Uses: `find_duplicates`, `preview_merge`
- Changes data: no. Read-only until you say yes. Merges can be undone.


## Prospecting

### 19. Find companies like my best customers

```text
Find 25 companies that match [describe your ideal customer: industry, size, region] and aren't already in my CRM. Show me the list before adding anything.
```

- Uses: `find_prospects`, `add_companies`
- Changes data: yes, after your OK. Saves a list for review and writes no records until you choose companies.
