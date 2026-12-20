# Zolt for AI agents: check before you post

Agents can check, draft and submit. Only a person approves.

Zolt holds what a business has said about itself: its website, its brand kit and the notes on its
boards. This repo connects an AI assistant to Zolt. Every claim in a draft (a price, a date, a
number, a place, a result) is checked against that material and comes back backed, not backed or
unclear, with the source quote. The draft then waits for a person to approve it in Zolt. There is no
approve tool, and nothing an agent writes is posted before a person (or Autopilot, under the owner's
own rules) approves it.

What an assistant can do here:

- **Write and make:** posts, linked threads, blog posts, emails, ads, scripts, pictures and carousels in
  the business's own voice, saved as drafts.
- **Change and schedule:** edit its own drafts, pick the accounts, time and each network's settings, and
  use the pictures and videos already in Zolt.
- **Work from what people say:** fix the posts a reviewer or client sent back, draft checked replies to
  comments, and suggest standing rules for the owner to accept.
- **Learn:** read how posts and accounts are doing, find open days and look up what is working in the
  market.

A post an assistant changes after approval goes back to a person.

It works with the hosted MCP server at `https://app.getzolt.ai/api/mcp`. Nothing from this repo runs
on your computer: it is one skill (instructions) and the server's address. Only what a tool call
sends, such as the draft's text, goes to Zolt.

## Connect

You need a Zolt account. The Free plan can connect an assistant with no card and includes 10
assistant checks in total. Reading, drafting and sending for approval don't count towards them.

- **By signing in, with no key.** Add the server address above as a custom connector in your assistant
  and sign in to Zolt as the business's owner.
- **With an API key,** for assistants and scripts that can't sign in. In Zolt, open Settings, then AI
  assistants & API, and make a key. It is shown once. Never commit it.

## Install

| Where | How |
|---|---|
| Claude Code, plugin | `/plugin marketplace add getzolt/zolt-agent`, then `/plugin install zolt@zolt-agent`. Leave the key empty and run `/mcp` to sign in, or enter a key; Claude Code keeps it in its credential store. |
| Claude Code, server only | Set `ZOLT_API_KEY`, then `claude mcp add --transport http zolt https://app.getzolt.ai/api/mcp --header "X-API-Key: ${ZOLT_API_KEY}"` |
| Gemini CLI | `gemini extensions install https://github.com/getzolt/zolt-agent`. It asks for your key. |
| The skill only | `npx skills add getzolt/zolt-agent` |
| Any other MCP client | The address above with the header `X-API-Key: <key>` or `Authorization: Bearer <key>` |

## Try it

- "Check this LinkedIn post against my business's facts before I post it."
- "Save this as a draft for Instagram on Friday at 9 and send it to me to approve."
- "Has my draft about the spring sale been approved yet?"
- "What did my client ask to change? Fix it and send it back."
- "What should we post next week?"

## If something goes wrong

- **Not connected, or a 401 answer:** the key is missing, mistyped or removed. Make a new one in Zolt
  and enter it again.
- **The free checks are used up:** the assistant can still draft and send for approval. Each check
  after that needs a paid plan.
- **A check couldn't run:** it isn't charged. Ask the assistant to try again.

Help: https://getzolt.ai/contact · Docs: https://getzolt.ai/developers/mcp · Privacy:
https://getzolt.ai/privacy

## What is here

| Path | What |
|---|---|
| `skills/check-before-you-post/` | The skill: check, fix, re-check, draft, submit, stop |
| `.claude-plugin/`, `.mcp.json` | Claude Code plugin and marketplace |
| `gemini-extension.json` | Gemini CLI extension |
| `.cursor-plugin/`, `mcp.json` | Grok Build (formerly Cursor) plugin |
| `registry/server.json` | Official MCP Registry entry (`ai.getzolt/zolt`) |
| `assets/logo.png` | Zolt's icon |

Raise `version` in every plugin manifest together when anything here changes. The registry entry
follows the server's own version.

MIT licence: see `LICENSE`.
