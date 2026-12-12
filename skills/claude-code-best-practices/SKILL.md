---
name: claude-code-best-practices
description: Use when setting up, reviewing, or improving a Claude Code workflow. Covers CLAUDE.md, specific prompts, verification loops, hooks, permissions, sandboxing, skills, subagents, context and cost control, and unattended or scheduled runs. Trigger on Claude Code configuration, hooks, permissions, skills, subagents, CI, or "best practices".
---

# Claude Code Best Practices

A small router skill. Read only the reference that matches the current task.

## Core idea

Every instruction is either **non-deterministic** (Claude decides whether to follow it: prompt, `CLAUDE.md`, skill) or **deterministic** (Claude Code enforces it: hook, deny rule, managed setting). Use non-deterministic guidance by default; move a rule to deterministic enforcement only when it must have zero exceptions.

## Routing table

| If the task is about... | Read |
|---|---|
| Choosing between guidance and hard enforcement | [references/00-deterministic-vs-nondeterministic.md](references/00-deterministic-vs-nondeterministic.md) |
| Giving Claude project knowledge it cannot infer | [references/01-tell-claude-what-it-cant-see.md](references/01-tell-claude-what-it-cant-see.md) |
| Writing a better prompt | [references/02-write-specific-prompt.md](references/02-write-specific-prompt.md) |
| Exploring an unclear feature before coding | [references/03-brainstorm-first.md](references/03-brainstorm-first.md) |
| Writing or trimming `CLAUDE.md` | [references/04-keep-claude-md-short.md](references/04-keep-claude-md-short.md) |
| Scoping rules to part of the repo | [references/05-scope-rules.md](references/05-scope-rules.md) |
| Saving team procedures as skills | [references/06-team-procedures-skills.md](references/06-team-procedures-skills.md) |
| Connecting CLIs and MCP servers | [references/07-connect-tools.md](references/07-connect-tools.md) |
| Giving Claude a pass/fail check | [references/08-give-check.md](references/08-give-check.md) |
| Reviewing work against a spec | [references/09-review-against-spec.md](references/09-review-against-spec.md) |
| Enforcing a check with a Stop hook | [references/10-stop-hook-check.md](references/10-stop-hook-check.md) |
| Deciding what must never happen | [references/11-enforce-rules.md](references/11-enforce-rules.md) |
| Enforcing steps with hooks | [references/12-enforce-steps-hooks.md](references/12-enforce-steps-hooks.md) |
| Limiting files, commands, and network access | [references/13-limit-access.md](references/13-limit-access.md) |
| Choosing user, repo, or organization scope | [references/14-choose-who-rule-applies.md](references/14-choose-who-rule-applies.md) |
| Changing permission mode | [references/15-change-permission-mode.md](references/15-change-permission-mode.md) |
| Changing model or effort | [references/16-change-model-effort.md](references/16-change-model-effort.md) |
| Understanding subagent cost and value | [references/17-subagent-costs.md](references/17-subagent-costs.md) |
| Reducing token and context spend | [references/18-keep-cost-context-down.md](references/18-keep-cost-context-down.md) |
| Steering a live session | [references/19-steer-session.md](references/19-steer-session.md) |
| Preparing an unattended run | [references/20-unattended-runs.md](references/20-unattended-runs.md) |
| Running Claude from a script or CI | [references/21-run-from-script.md](references/21-run-from-script.md) |
| Starting runs on a schedule or event | [references/22-scheduled-event-runs.md](references/22-scheduled-event-runs.md) |

## Ready-to-copy assets

- [assets/CLAUDE.md](assets/CLAUDE.md) — short project memory template.
- [assets/settings.json](assets/settings.json) — permissions plus Stop and PostToolUse hooks.
- [assets/reviewer.md](assets/reviewer.md) — read-only reviewer subagent.
- [assets/release-SKILL.md](assets/release-SKILL.md) — manually invoked release skill.

## Operating rules

1. Start with the smallest intervention: a better prompt, then `CLAUDE.md`, then a skill, then deterministic enforcement.
2. Never add a hook for a preference. Never leave a zero-exception rule in `CLAUDE.md`.
3. Every task should have a check Claude can run and evidence it can show.
4. Before an unattended run, define done, allowed actions, a stop limit, and a human approver.
5. Keep context clean: `/clear` between unrelated tasks and `/compact` with a focus when needed.
