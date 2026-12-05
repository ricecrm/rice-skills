# Rice CRM skills, rules and starter prompts

Ready-made skill, editor rules and prompts for using [Rice CRM](https://ricecrm.ai) through your favorite AI.

Rice is an agent-native CRM. You connect it as a remote MCP server at `https://mcp.ricecrm.ai/mcp`, sign in, and click **Allow**. That creates a free workspace (or connects an existing one). Signing in alone does not create a workspace; going through [checkout](https://auth.ricecrm.ai/checkout) also creates one. If you sign in with email, the link and 6-digit code work once, for 15 minutes, and only in the browser where you started. Never paste the code into your favorite AI. Rice will never ask for it.

Docs: [https://ricecrm.ai/docs](https://ricecrm.ai/docs) · Pricing: [https://ricecrm.ai/pricing](https://ricecrm.ai/pricing) · Support: [https://ricecrm.ai/support](https://ricecrm.ai/support)

## What's in this repo

| Path | What it is |
| --- | --- |
| [`rice-crm/`](rice-crm) | The Rice skill (`SKILL.md` plus `references/tools.md`). Upload or install this folder as a skill in Claude, Claude Code, Cursor, or any client that loads [Agent Skills](https://agentskills.io). |
| [`rules/`](rules) | A Cursor rule (`rice-crm.mdc`), an `AGENTS.md` snippet, and a one-click Cursor MCP install link. |
| [`starter-prompts/`](starter-prompts) | 19 prompts you can paste into your favorite AI once Rice is connected. |

A Claude Code plugin (MCP connector, this skill, and slash commands) lives in a separate marketplace repo: [ricecrm/rice-claude-plugins](https://github.com/ricecrm/rice-claude-plugins). A Cursor plugin lives in [ricecrm/rice-cursor-plugin](https://github.com/ricecrm/rice-cursor-plugin).

## Connect Rice

1. Add the remote MCP server `https://mcp.ricecrm.ai/mcp` in your favorite AI.
2. Sign in with Google or email, then click **Allow**.
3. Keep sign-in on the original browser page. Do not paste the email code into the assistant.

Step-by-step guides are in the [docs](https://ricecrm.ai/docs).

## Pricing

- Free up to 1,000 core records, no card.
- $50/month company-wide license, unlimited users, up to 100,000 records.
- Contact us above 100,000. Activities are unlimited and do not count toward the limit.

## What the skill covers

Search-before-create, safe updates, review holds on amounts and close dates, and workflows for logging a meeting from notes, reviewing the pipeline, checking the forecast, deal coaching, importing from Salesforce or a CSV, and cleaning up duplicates.

A default connection lists 32 tools. For everyone except ChatGPT, that is 29 core tools plus `get_workspace_status`, `discover_tools` and `enable_tools`. ChatGPT gets the same 29 core tools plus `delete_record`, `restore_record` and `list_deleted_records`. ChatGPT does not list discovery, billing, leads, imports or Salesforce tools; those happen in another assistant or the admin console.

A hosted CSV or Excel import may be up to 50 MiB and 200,000 rows.

## License

MIT. Copyright Rice CRM, LLC. See [LICENSE](LICENSE).
