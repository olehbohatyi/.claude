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

Ask Claude to `write a hook that blocks edits to the migrations folder`, then check `/hooks`. The hook is a `PreToolUse` hook that exits with code 2 for paths under `migrations/`. Add an `Edit(./migrations/**)` deny rule to cover shell commands too.

Do not overdo it. A hook is for a rule with zero exceptions. "Prefer named exports" has exceptions and belongs in `CLAUDE.md`.

## Notes

- Hook handler types: shell `command` (usual), `http` POST, `mcp_tool` call, and `prompt`/`agent` (a model decides, so not deterministic).
- The formatter hook above only sees `Edit` and `Write`. To also format files changed by shell commands such as `sed -i`, add a hook that scans the working tree for changed files.
- Test it: ask Claude to add a badly indented line to a file Prettier formats; the saved file should come back fixed.
- `npx prettier` is an example; use the project's formatter.
