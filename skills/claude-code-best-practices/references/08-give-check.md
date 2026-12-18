# Give Claude a check to run

Claude stops when work looks done. A pass/fail check lets it close the loop itself: make the change, run the check, read the output, fix, and repeat.

## Good checks

- A test file.
- A build exit code.
- A linter.
- A script that diffs output against a fixture.
- A browser screenshot next to a mockup.

If the repo already has one, the most useful line in `CLAUDE.md` is the command that runs it.

## Enforcement levels

1. In the prompt: "run the auth tests after, and keep going until they pass."
2. As a goal: `/goal all tests in tests/auth pass and lint is clean`. A separate model checks the condition against the conversation after every turn and Claude keeps going until it is met. Rarely needed in a live session; useful for long background runs where Claude may end a turn with a progress summary while items are still open.
3. As a `Stop` hook: Claude Code blocks the end of the turn until the script passes (exceptions: the block cap and structured output, see ref 10).
4. By a reviewer: `/code-review` reviews the diff in a fresh subagent.

Always ask for evidence: the command and its output, or the screenshot. "All tests pass" alone is weak. For an unwatched session, use `/verify` to build and run the app.

`/verify` has Claude build and run the app and look at the result, which catches problems tests and typechecks miss. Reading the evidence is faster than rerunning the check yourself.
