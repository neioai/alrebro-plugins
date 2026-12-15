# MCP tool annotations — Alrebro (21 tools)

Server: `https://mcp.alrebro.com/mcp` (Streamable HTTP). These hints are served
live in `tools/list` (`readOnlyHint`, `destructiveHint`, `openWorldHint`,
`idempotentHint`) from `src/lib/mcp/types.ts` in the web repo — this file
mirrors them for directory reviewers.

| Tool | Scope | readOnly | destructive | openWorld | idempotent | Reason |
|---|---|---|---|---|---|---|
| `list_projects` | read | true | false | false | true | Reads own projects only. |
| `get_visibility_summary` | read | true | false | false | true | Stored answers only. |
| `list_prompts` | read | true | false | false | true | Stored data only. |
| `get_prompt_answers` | read | true | false | false | true | Stored quoted answers. |
| `get_competitors` | read | true | false | false | true | Stored analysis. |
| `get_citation_gaps` | read | true | false | false | true | Stored analysis. |
| `get_site_health` | read | true | false | false | true | Stored audit. |
| `list_tasks` | read | true | false | false | true | Stored tasks. |
| `get_alerts` | read | true | false | false | true | Stored alerts. |
| `get_report_link` | write | false | true | true | false | Creates share link and revokes previous link; link works outside account. |
| `add_prompts` | write | false | false | false | false | Adds rows, counts against plan limit; duplicates not guaranteed merged. |
| `pause_prompt` | write | false | false | false | true | Toggles one prompt; repeat same state. |
| `update_task_status` | write | false | false | false | true | Sets status; repeat same state. |
| `start_rescan` | write | false | false | true | false | Queues scan against external AI engines; counts against rescans. |
| `create_content_brief` | write | false | false | true | false | Creates brief, may call a model; counts against briefs. |
| `generate_schema` | write | false | false | false | false | No stored change but consumes monthly tool-use quota. |
| `generate_llms_txt` | write | false | false | false | false | No stored change but consumes monthly tool-use quota. |
| `generate_faq` | write | false | false | false | false | No stored change but consumes monthly tool-use quota. |
| `request_help` | write | false | false | true | false | Creates request visible to Alrebro team; duplicate guard exists. |
| `get_help` | public | true | false | false | true | Public knowledge base, rate-limited, no account data. |
| `run_free_scan` | public | false | false | true | false | Public; queues scan of external website and emails results; rate-limited. |

Notes:
- Read tools return only the connected user's own stored data (OAuth or API
  key, plan-gated). Quoted AI answers are labelled third-party data.
- Every write tool description says "Confirm with the user first".
- No billing, payment, delete-account or admin tools exist.
- Public tools (`get_help`, `run_free_scan`) need no account and are
  rate-limited per IP/email with hard daily cost caps.
