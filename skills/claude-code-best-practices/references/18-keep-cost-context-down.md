# Keep cost and context down

Every request sends the whole conversation. A session with three unrelated tasks re-reads all three on every turn of the fourth.

## Diagnose

Run `/usage`. It breaks usage down by skill, subagent, plugin, and MCP server, and flags long context or frequent cache misses above 10% of usage.

## Fix

- `/clear` between unrelated tasks.
- `/clear oauth-migration` names the session you are leaving so you can resume it later.
- `/compact keep the API changes and the test commands` compacts with a focus.
- Watch background work: `/loop`, goal checks, and subagents keep sending requests.
- Start a fresh session when you do not need history.

## Cache lifetime

About one hour on a subscription; five minutes on an API key, cloud provider, or usage credits. Subagents get five minutes unless changed. On the one-hour cache, a session past about 200K tokens that sits idle is compacted before the cache expires.

## Context size

Most current models have a 1M-token window with auto-compaction, so running out is rare; you mainly pay for context you do not need. Cache reads are discounted while warm and full price after expiry. `/compact` is itself a large request on a long session, more so after the cache expired. `/usage` works on Pro, Max, Ultra, Team, and Enterprise.
