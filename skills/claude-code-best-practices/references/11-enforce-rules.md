# Enforce rules that can't have exceptions

Move zero-exception rules out of `CLAUDE.md` and into configuration the harness applies.

Examples:

- Never read `.env`.
- Always run the formatter after editing.
- Don't touch the migrations folder.

## Choose the mechanism

| Rule | Mechanism |
|---|---|
| Never read secrets | `deny` permission rule |
| Always format after edit | `PostToolUse` hook |
| Never edit migrations | `PreToolUse` hook plus deny rule |
| No network to a domain | `WebFetch` deny rule plus sandbox |
| Organization-wide policy | Managed settings |

Use `command`, `http`, or `mcp_tool` hooks for real enforcement. `prompt` and `agent` hooks ask another model, so they are not deterministic. Add `onFailure: "block"` when a crashed or timed-out hook should also stop the action.
