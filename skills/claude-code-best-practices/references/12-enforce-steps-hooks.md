# Enforce steps with hooks

Hooks run at fixed points: before or after a tool call, when Claude stops, when a session starts.

## Formatter after every edit

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "f=$(jq -r '.tool_input.file_path') && npx prettier --write --ignore-unknown \"$f\""
          }
        ]
      }
    ]
  }
}
```

## Block migrations

Use a `PreToolUse` hook that exits with code 2 for paths under `migrations/`. Add an `Edit(./migrations/**)` deny rule to cover shell commands too.

Do not overdo it. A hook is for a rule with zero exceptions. "Prefer named exports" has exceptions and belongs in `CLAUDE.md`.
