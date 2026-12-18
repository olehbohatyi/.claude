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

## Same concern, both forms

| | Non-deterministic (Claude decides) | Deterministic (Claude Code enforces) |
|---|---|---|
| What to do | Prompt, `CLAUDE.md`, skills Claude picks up itself | Hooks, skills only you can start |
| What it can touch | Auto mode classifier | Deny rules, sandbox in strict mode, managed settings |
| When it is done | Request for evidence, `/goal`, `/code-review` | Tests, typecheck, `Stop` hook, CI |
| How much it spends | Effort level, Claude's pace | `--max-turns`, `--max-budget-usd` with `-p`, a spend limit |
| Last word | Claude's summary | Branch protection, a person approving the merge |

Most of the time let Claude decide: with the real code in front of it, it judges exceptions better than a rule written in advance. Deterministic is for rules that must hold regardless, even niche ones such as "never edit the generated client in `src/gen/`" or "always run the license-header script after creating a file". Auto mode already blocks the dramatic cases (production deploy, force push over others' work).
