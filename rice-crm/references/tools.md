# Rice tools, by group

Source: the live Rice MCP server, checked against https://ricecrm.ai/docs on 2026-12-05. Use `get_help` for how to use Rice itself.

## How a connection starts (32 tools)

Rice lists 32 tools at the start of a connection, in two slightly different sets.

**Everyone except ChatGPT:** the 29 core tools below, plus `get_workspace_status`, `discover_tools`, and `enable_tools`. Everything else is enabled on demand with `discover_tools` then `enable_tools {groups: [...]}`.

**ChatGPT:** the same 29 core tools, plus `delete_record`, `restore_record`, and `list_deleted_records`. ChatGPT does not list or call `discover_tools`, `enable_tools`, `get_workspace_status`, or any billing tool. Billing, leads, imports, Salesforce, and admin work happen in another assistant or the admin console.

## Core (29 tools on every connection)

| Tool | Use it to |
| --- | --- |
| `search_records` | Find contacts and accounts by name, email, domain or LinkedIn company URL. First step for any person or company |
| `search_opportunities` | Find deals by name or account name. Before `create_opportunity` |
| `list_accounts`, `get_account`, `create_account`, `update_account` | Companies. Firmographics have their own fields (`hq_address`, `employee_count`, `revenue_minor`, `linkedin_url`) |
| `list_contacts`, `get_contact`, `create_contact`, `update_contact` | People. `company_id` is an alias of `account_id` |
| `list_opportunities`, `get_opportunity`, `create_opportunity`, `update_opportunity` | Deals. Filters include `min_days_in_stage`, `has_next_step`, `close_date_from/to` |
| `list_pipelines` | Pipelines, stages in order, stage ids, probabilities, required fields |
| `aggregate_opportunities` | Totals, counts, rankings, trends, win rate; `group_by` owner, manager, team, close_quarter, close_month, type, stage, status, account_country |
| `query_records` | List, count or group any records by any field; renders a card |
| `pipeline_report` | Open deals by stage and what changed over `compare_days` |
| `forecast_report` | Commit, best case, pipeline and Closed Won for a window (`from`, `to`) |
| `stage_conversion_report` | Win rate and funnel conversion |
| `revenue_growth_report` | Revenue or deals over months, quarters or years |
| `list_tasks`, `create_task`, `complete_task` | Follow-ups. `create_task` needs `title` and `links` |
| `list_activities`, `log_activity` | Timeline of calls, meetings, emails, notes. `log_activity` needs `type` and `occurred_at` |
| `describe_schema` | Field keys and types, custom fields and `ai_write_mode`, close policy |
| `list_members` | Members, roles, managers, teams (owners and admins) |
| `get_help` | Search Rice's help articles |

## Also listed at the start (everyone except ChatGPT)

| Tool | Use it to |
| --- | --- |
| `get_workspace_status` | Workspace kind and plan, record usage against the free limit, `salesforce_live`, `next_step` |
| `discover_tools`, `enable_tools` | Find and turn on tools outside the core set |

## Also listed at the start (ChatGPT)

| Tool | Use it to |
| --- | --- |
| `delete_record`, `restore_record`, `list_deleted_records` | Preview a delete, list deleted records, and restore for 30 days. On other clients these are in the `records` group |

## Groups (enable on demand)

| Group | Tools |
| --- | --- |
| `capture` (notes, emails, transcripts, spreadsheets into records) | `submit_source`, `commit_extraction`, `get_record_citations` |
| `activity` | `log_meeting_notes`, `propose_deal_update`, `whats_due_today`, `get_activity`, `update_activity`, `update_task`, `list_notifications`, `mark_notifications_read` |
| `deals` | `move_stage`, `suggest_stage`, `get_pipeline`, `define_stage`, `update_stage`, `preview_stage_remap`, `commit_stage_remap`, `get_close_policy`, `get_account_rollup`, `list_review_items` |
| `reports` | `deal_attention_report`, `deals_by_stage_report`, `pipeline_by_quarter_report`, `time_in_stage_report`, `rep_ranking_report`, `rep_revenue_report`, `opportunity_duration_report`, `deal_duration_report`, `get_account_metrics_history`, `set_report_color` |
| `forecasting` | `forecast_rollup_report`, `forecast_changes_report`, `adjust_forecast`, `set_quota`, `get_quota` |
| `coaching` | `get_opportunity_coaching` (alias `get_deal_coaching`), `record_coaching_feedback` (alias `record_deal_coaching_feedback`) |
| `leads` (16 tools) | `create_lead`, `get_lead`, `update_lead`, `list_leads`, `list_my_leads`, `search_leads`, `preview_lead_conversion`, `convert_lead`, `undo_lead_conversion`, `find_duplicates`, `preview_merge`, `merge_records`, `undo_merge`, `lead_report`, `import_salesforce_leads`, `commit_salesforce_lead_import` |
| `imports` (CSV and Excel) | `list_import_targets`, `start_import`, `update_import`, `get_import`, `list_imports`, `commit_import`, `undo_import` |
| `salesforce` | `connect_salesforce`, `disconnect_salesforce`, `salesforce_status`, `salesforce_export_guide`, `import_salesforce_export`, `get_salesforce_import`, `commit_salesforce_import`, `start_salesforce_sync`, `get_salesforce_sync_status`, `get_salesforce_sync_report`, `set_salesforce_sync_schedule`, `list_salesforce_sync_owners`, `set_salesforce_reminder` |
| `prospecting` | `find_prospects`, `list_prospect_lists`, `get_prospect_list`, `update_prospect_list`, `remove_prospects`, `add_prospects`, `import_prospects`, `add_companies`, `delete_prospect_list` |
| `workflows` (deal automation) | `list_workflow_templates`, `create_workflow_rule`, `update_workflow_rule`, `list_workflow_rules`, `simulate_workflow_rule`, `enable_workflow_rule`, `disable_workflow_rule`, `test_workflow_rule`, `list_workflow_runs`, `set_workflow_settings` |
| `routing` | `list_routing_rules`, `get_routing_rule`, `create_routing_rule`, `update_routing_rule`, `delete_routing_rule`, `reorder_routing_rules`, `list_routing_pools`, `create_routing_pool`, `update_routing_pool`, `delete_routing_pool`, `pause_routing_rep`, `resume_routing_rep`, `simulate_routing`, `explain_routing`, `routing_history`, `reroute_leads` |
| `sync` (email, calendar, note takers) | `list_sync_connections`, `get_connect_link`, `sync_now`, `get_sync_settings`, `list_privacy_rules`, `add_privacy_rule`, `create_note_taker_inbox`, `disconnect_sync_account` |
| `records` | `delete_record`, `list_deleted_records`, `restore_record` |
| `workspace` | `list_workspaces`, `switch_workspace`, `create_teammate_invite`, `create_pipeline_share`, `start_workspace_claim`, `verify_domain`, `manage_custom_fields`, `manage_industries`, `set_account_industries`, `capabilities_report` |
| `admin`, `security`, `support`, `billing` | Members and roles, audit log, SSO and security settings, feedback and support, plan and checkout links (owners and admins) |

## Error and status codes you will see

`POSSIBLE_DUPLICATE`, `DUPLICATE`, `VERSION_CONFLICT`, `NOT_FOUND`, `FIELD_LOCKED`, `pending_review`, `pending_approval` (`close_request`), `PERSON_CONFIRMATION_REQUIRED`, `UNDO_BLOCKED`, `SALESFORCE_NOT_CONNECTED`, `SALESFORCE_RECONNECT_REQUIRED`, `SELF_IMPORT_OFF`. When unsure: `get_help {question: "<code>"}`.
