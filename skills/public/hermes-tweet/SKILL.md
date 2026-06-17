---
name: hermes-tweet
skill: hermes-tweet
version: 1.0.0
summary: Use Hermes Tweet for read-first X/Twitter research and approval-gated actions through Hermes Agent.
description: Use when a user asks to research X/Twitter, monitor trends or mentions, inspect account context, plan launch listening, or run approval-gated social actions through Hermes Agent. Keeps discovery read-first with tweet_explore and tweet_read, and uses tweet_action only after explicit confirmation.
---

# Hermes Tweet

Use this skill when the user needs X/Twitter research or controlled X account workflows through the Hermes Tweet Hermes Agent plugin.

Hermes Tweet is a native Hermes Agent plugin. It exposes a least-privilege toolset for X/Twitter workflows:

- `tweet_explore` searches the bundled endpoint catalog without network access.
- `tweet_read` calls catalog-listed read-only endpoints after `XQUIK_API_KEY` is configured.
- `tweet_action` calls write-like or private endpoints only when `HERMES_TWEET_ENABLE_ACTIONS=true` and the user has approved the exact action.

Official package and install guide: https://github.com/Xquik-dev/hermes-tweet#readme

## Required Inputs

Ask for missing details before using the workflow:

- Hermes runtime location: local CLI, Desktop-backed runtime, or remote gateway.
- Task goal: research, monitoring, account status, trend discovery, publishing, DM, follow, webhook, monitor, draw, or extraction workflow.
- Target accounts, keywords, tweet URLs, lists, trend category, or time window.
- Whether the task must stay read-only or may use account-changing actions.
- Confirmation that `XQUIK_API_KEY` is configured in the Hermes runtime environment when read or action calls are needed.

## Setup Check

If Hermes Tweet is not installed, tell the user to install and enable it:

```bash
hermes plugins install Xquik-dev/hermes-tweet --enable
```

If it is installed but not enabled, tell the user to run:

```bash
hermes plugins enable hermes-tweet
hermes tools list
```

For a non-interactive install, remind the user to set `XQUIK_API_KEY` in the runtime environment or `~/.hermes/.env`. If the key is missing, only `tweet_explore` should be available. That is expected safe gating.

Keep `HERMES_TWEET_ENABLE_ACTIONS=false` for unattended research, cron, and gateway workflows. Set it to `true` only for sessions that intentionally need posting, replies, likes, DMs, follows, monitor changes, webhook changes, media changes, draw operations, or other account actions.

## Workflow

1. Restate the user's goal and classify it as read-only or action-capable.
2. Use `tweet_explore` first with a short query for the needed route family.
3. Pick only catalog-listed endpoints returned by `tweet_explore`.
4. Use `tweet_read` for read-only routes such as search, trends, account status, tweet details, timelines, lists, media, monitors, radar, draws, or exports.
5. Before any `tweet_action`, state the endpoint, method, payload, target account, and reason in plain language.
6. Call `tweet_action` only after explicit user approval and only when `HERMES_TWEET_ENABLE_ACTIONS=true`.
7. Summarize results with evidence, gaps, and next actions. Do not expose secrets, raw tokens, cookies, or private runtime details.

## Output Structure

For research and monitoring tasks, return:

```markdown
# X/Twitter Findings

## Query
- Goal:
- Endpoint family:
- Time window:

## Signals
- Finding:
- Evidence:
- Confidence:

## Gaps
- Missing access or data:
- Follow-up route:

## Recommended Next Step
- Read-only next step:
- Action step, if explicitly approved:
```

For action-capable tasks, return a confirmation block before calling the action:

```markdown
# Action Confirmation

Endpoint:
Method:
Reason:
Payload summary:
Account or target:
Risk check:

Reply with approval before I call tweet_action.
```

## Quality Checks

Before finishing, verify:

- `tweet_explore` was used before any endpoint call.
- No endpoint path was guessed.
- Read-only tasks did not call `tweet_action`.
- Any action used explicit user approval and a clear reason.
- Missing `XQUIK_API_KEY` was treated as configuration, not failure.
- Public output avoids secrets, raw cookies, private runtime details, and internal implementation claims.

## Example Trigger Phrases

- "Use Hermes Tweet to monitor X mentions for this launch."
- "Find recent X trends around this keyword without posting anything."
- "Check my X account status through Hermes Tweet."
- "Draft a reply plan, then ask me before posting through tweet_action."
