# Run sessions in parallel

Give each piece of parallel work its own checkout so edits cannot collide.

- `claude -w feature-auth` starts a session in a new git worktree.
- The desktop app runs several worktree sessions side by side; cloud sessions run them off your machine.

## A worktree is a fresh checkout

Gitignored files such as `.env` are missing and dependencies are not installed.

- List the gitignored files you need in `.worktreeinclude` at the repo root (same syntax as `.gitignore`). Claude Code copies them into every worktree it creates.
- Keep it to small files. It copies, it does not link, so `node_modules` there means a full copy per worktree.
- For large directories use the `worktree.symlinkDirectories` setting, or put the install command in `CLAUDE.md`.

```text
.env
.env.local
config/dev-credentials.json
```

## Cleanup

- Exiting an unnamed worktree session removes the worktree if `git status` is clean and there are no new commits. Otherwise, or if the session was named with `-n` or `/rename`, Claude Code asks.
- Worktrees left by subagents and background sessions are removed automatically once older than `cleanupPeriodDays` and holding no work.
- `claude -p --worktree` exits without asking, so clean up yourself: `git worktree remove <path>` (run `git worktree unlock <path>` first if git says it is locked).

## Large mechanical changes

`/batch migrate every handler to the v2 response helpers` splits the work into 5 to 30 units and shows the plan. After approval each unit gets its own worktree and opens a PR or reports what happened.

`claude agents` (research preview) shows everything running in the background on your machine on one screen.

## A second session as reviewer

One session writes the code; another reviews `@src/middleware/rateLimiter.ts` without having watched it written. Paste the findings back into the first. Same idea as `/code-review`, with you carrying the messages.
