# Enforce the check with a Stop hook

A `Stop` hook runs when Claude tries to end its turn. Exit code 2 blocks the stop. Stderr is returned to Claude as the reason it cannot finish.

`.claude/settings.json`:

```json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          { "type": "command", "command": "pnpm tsc --noEmit 1>&2 || exit 2" }
        ]
      }
    ]
  }
}
```

Test it by asking for a change that breaks a type. Claude receives the compiler errors and keeps working until `tsc` passes.

If the hook blocks eight consecutive stops with no tool call between them, Claude Code overrides the next block. Raise the cap with `CLAUDE_CODE_STOP_HOOK_BLOCK_CAP`.

The harness can still end the turn despite a block: the block cap above, and structured Stop output that matches your schema. Ready-made version: [../assets/settings.example.json](../assets/settings.example.json).
