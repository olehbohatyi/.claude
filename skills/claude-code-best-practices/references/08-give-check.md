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
2. As a goal: `/goal all tests in tests/auth pass and lint is clean`.
3. As a `Stop` hook: the harness blocks the end of the turn until the script passes.
4. By a reviewer: `/code-review` reviews the diff in a fresh subagent.

Always ask for evidence: the command and its output, or the screenshot. "All tests pass" alone is weak. For an unwatched session, use `/verify` to build and run the app.
