# Keep CLAUDE.md short

`CLAUDE.md` loads into every session. Every line costs attention on every task.

## What belongs

- Exact install, test, typecheck, lint, and single-test commands.
- Misleading code: old patterns, live-looking-unused directories.
- Decisions not present in the repo: error helpers, deploy process, migration review.
- Anything corrected twice already.

## Template

```markdown
# Commands
- Install: pnpm install
- Run one test file: pnpm vitest run path/to/file.test.ts
- Typecheck: pnpm tsc --noEmit

# Conventions
- Use the error helpers in src/lib/errors.ts, never throw raw strings
- src/legacy/ is still live but don't copy its patterns into new code

# Gotchas
- Integration tests need DATABASE_URL set, see .env.example
```

## Maintenance

- `/context all` in a session confirms Claude loaded the file.
- `/init` generates a starting file. Remove most of it.
- Stay under roughly 200 lines.
- `/doctor` suggests cuts.
- `/doctor prompt-audit` flags stale or contradictory instructions.
- Personal preferences go in `CLAUDE.local.md`, which is gitignored.

If Claude keeps ignoring a line, the file is too long or the rule belongs in a hook. Adding IMPORTANT rarely fixes it.

A line like "always typecheck before you finish" works most of the time, not every time. To enforce it, use a `Stop` hook (ref 10). Keep only the command in `CLAUDE.md` so Claude can check as it goes.
