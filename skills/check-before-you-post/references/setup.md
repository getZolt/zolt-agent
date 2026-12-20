# Connecting the Zolt MCP server

- **URL:** `https://app.getzolt.ai/api/mcp` (Streamable HTTP, JSON responses, stateless)
- **With a key:** made in Zolt under Settings, AI assistants & API. It is shown once. Keep it in your
  client's own setting for secrets or in an environment variable named `ZOLT_API_KEY`, never in a file
  you commit. Send it as `X-API-Key: <key>` or `Authorization: Bearer <key>`. Both work.
- **By signing in:** add the URL with no key and sign in to Zolt as the business's owner.
- **Plan:** every plan can connect. Free needs no card and includes 10 assistant checks in total.

Docs: https://getzolt.ai/developers/mcp

## Tools this skill uses

| Tool | What it does |
|---|---|
| `list_boards` / `list_businesses` | Which boards (and business) the key can write for |
| `get_brand_truth` | The business's facts and voice, to write from |
| `check_draft` | Checks the text's claims against the business's material (uses credits) |
| `check_url` | Same, for the text of a web page (uses credits; when the server offers it) |
| `list_accounts` | The connected social accounts a draft can target (when offered) |
| `create_draft` / `create_tile` | Saves the draft in Zolt; nothing is posted |
| `update_post` / `show_post` | Changes a draft you made; shows it as it will look |
| `get_feedback` | What people asked to change |
| `submit_for_approval` | Sends the draft to a person to approve |
| `get_approval_status` | Who approved, when, and whether it posted |

There is no approve tool. A person approves in the Zolt inbox.
