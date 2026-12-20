---
name: check-before-you-post
description: Use before publishing or scheduling any social post, ad, email or web page that states facts about a business (prices, numbers, dates, places, offers, results, claims). Checks every claim against the business's own material in Zolt, fixes or removes what is not backed, then sends the draft to a person to approve. Needs the Zolt MCP server connected.
metadata:
  openclaw:
    homepage: https://getzolt.ai/developers/mcp
    primaryEnv: ZOLT_API_KEY
    envVars:
      - name: ZOLT_API_KEY
        required: false
        description: Zolt API key for the MCP server. Not needed when the client signs in to Zolt instead.
---

# Check before you post

You write content for a business. Zolt holds what that business has said about itself (its
website, brand kit and the material on its boards). This skill makes sure every factual claim in
your draft is backed by that material, and that a person approves the draft before anything goes
out. You can check, draft and submit. Only a person approves.

## When to use it

Before you publish, schedule or hand over any post, ad, email or page that states a fact about a
business: a price, discount, number, date, place, opening time, product detail, result or
testimonial. If the text states no facts at all, you can skip the check, but still submit it for
approval.

## Steps

1. **Find the board.** Call `list_boards` (or `list_businesses` if the server offers it) and pick
   the board for this business. Read `get_brand_truth` for the facts and voice before you write.
2. **Check the draft.** Call `check_draft` with the full text and the target platforms
   (for example `["linkedin"]`). If you are writing from a web page, call `check_url` with the
   page's address instead, when the server offers it.
3. **Fix what is not backed.** The result says PASS or FLAG, with the reasons (and, where the
   server returns them, each claim with `backed`, `not_backed` or `unclear` and the source quote).
   For every claim that is not backed:
   - remove it, or change it to what the source quote says; or
   - ask the person for a source. **Never invent a source, a quote or a number.**
4. **Check again** until the result is PASS, or until the person tells you to keep a flagged claim.
   If they do, say which claim stays flagged when you submit.
5. **Create the draft.** If the server offers `create_draft`, call it with the text, the account
   ids from `list_accounts` and the time (for example `"2026-12-12T09:00"` in the business's time
   zone). Otherwise call `create_tile` with the board id and the text.
6. **Submit it.** Call `submit_for_approval` with the tile id and a one-line comment saying what
   the draft is and how the check went.
7. **Tell the person and stop.** Say: "Submitted. It is waiting for a person to approve it in
   Zolt." Do not say it is posted or scheduled. Call `get_approval_status` later if the person asks
   what happened.

## When the person wants Zolt to write it

If they ask for Zolt to write or make something, use Zolt's writers instead of writing it yourself:
`write_post` (a social post, one caption per platform, checked and saved as a draft), `write_content`
(blog post, email, ad, video script or hooks), `create_image` or `create_carousel` (pictures; pass the
media ids to the draft) and `revise_content` (change what Zolt wrote). These use the business's
credits. If an answer says `working`, call `get_content` until it is ready; asking again makes a
second one. Not every server offers the picture tools. Then go on from step 6.

## Never

- Never try to approve. There is no approve tool, and you must not look for a way around that.
- Never post the draft yourself while it is waiting for approval.
- Never tell the person a post is live until `get_approval_status` shows it published.
- Never put an API key in a file, a commit, a chat message or a URL.

## When something goes wrong

- **Not enough credits** (`insufficient_credits`, or an HTTP 402): stop and tell the person their
  Zolt Credits balance is too low for the check. Do not retry.
- **Free checks used up** (`free_checks_used`): tell the person the Free plan's assistant checks are
  used up. You can still save the draft and submit it, saying it was not checked. Do not retry.
- **Plan or permission** (`plan_required`, `scope_missing`, HTTP 401 or 403): tell the person the
  key or plan does not allow this step, and point them to Settings in Zolt. Do not retry.
- **Check unavailable** (`check_unavailable`, a timeout): retry once. If it fails again, tell the
  person and stop. Do not submit an unchecked draft as if it had passed.
- **Rate limited** (`rate_limited`, HTTP 429): wait the number of seconds given, then retry once.
- **Board ambiguous**: ask the person which board, listing the names.

## Setup

Connect the Zolt MCP server first: see `references/setup.md`, or https://getzolt.ai/developers/mcp.
