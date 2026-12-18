# Put team procedures in skills

A skill is a procedure or piece of team knowledge stored at `.claude/skills/<name>/SKILL.md`.

Use skills for release steps, incident runbooks, API documentation conventions, and other knowledge Claude cannot infer.

## Context advantage

Claude sees the skill name and description in every session, but reads the full file only when the task calls for it. A long procedure in a skill does not weigh on unrelated work the way `CLAUDE.md` would.

## Side effects

For workflows that change external state, add `disable-model-invocation: true`. The skill then runs only when the user types `/release` or the skill name.

```markdown
---
name: release
description: Cut a new release. Bumps the version, writes the changelog, tags it, and pushes the tag so CI can publish.
disable-model-invocation: true
---
1. Make sure you're on main with a clean tree. If not, stop and ask.
2. Run `pnpm changeset version` and commit the result.
3. Summarize merged PRs into CHANGELOG.md, one line each, user-facing changes only.
4. Tag `v<new version>` and push the tag. CI publishes; never publish from your machine.
```

## Notes

- The "only write what Claude cannot find itself" rule applies to skills too.
- `disable-model-invocation: true` means Claude cannot start the skill on its own; it runs only when you type `/<name>`.
- Full copy of this example: [../assets/release-SKILL.md](../assets/release-SKILL.md).
