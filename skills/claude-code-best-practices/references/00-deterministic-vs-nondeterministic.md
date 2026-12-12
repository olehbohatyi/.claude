# Deterministic vs non-deterministic instructions

## Decision rule

Use a prompt, `CLAUDE.md`, or skill when Claude should exercise judgment. Use a hook, deny rule, sandbox, or managed setting when the rule must hold every time.

| Layer | Who decides | Good for |
|---|---|---|
| Prompt | Claude | One-off intent, scope, preferences |
| `CLAUDE.md` | Claude | Stable project facts and commands |
| Skill | Claude or user | Reusable procedures and team knowledge |
| Hook | Claude Code | Steps that must always run or never run |
| Deny rule | Claude Code | Files, commands, domains that are off-limits |
| Sandbox | OS | Hard filesystem and network boundary |
| Managed settings | Organization | Non-overridable security policy |

## Smell test

- If you keep adding emphasis to a `CLAUDE.md` line and Claude still misses it, move the line to a hook.
- If a hook enforces a mere preference, delete it and let Claude decide.
- Keep the enforced set small. Every hook and deny rule needs maintenance.
