# Know what subagents cost

Claude delegates broad searches to the built-in Explore agent, forks side tasks, and runs subagents in the background.

## Where they pay off

- Independent work in parallel.
- Keeping long output out of the main conversation.
- A reviewer that did not see how the code was written.
- Giving a task fewer tools, such as read-only review.

## What they cost

Every subagent sends its own requests against the same usage. A fresh subagent must gather context your conversation already had, so it can be slower.

By default it uses the same or a smaller model, so you get parallelism or fresh eyes, not a smarter answer.

## Reduce cost

- Set `model: haiku` for simple subagent work.
- Ask for short summaries.
- Check `/usage` by subagent type.
- Give a custom reviewer only `tools: Read, Grep, Glob`.

`.claude/agents/reviewer.md`:

```markdown
---
name: reviewer
description: Reviews changed files against the spec they were built from. Use after implementing a feature, before opening the PR.
tools: Read, Grep, Glob
---
You're reviewing code you didn't write. Compare the changed files against the spec you're given,
check that every requirement is implemented and the listed edge cases have tests,
and report only the gaps that affect correctness. Skip style.
```

## Defaults

- Broad codebase searches go to the built-in Explore agent.
- Side tasks are forked while fork mode is on (the default).
- Subagents Claude starts run in the background by default.
- A custom agent limited to `Read, Grep, Glob` is limited by Claude Code, not by a prompt.
- Good Haiku jobs: collecting files that import a module, checking links in docs.
