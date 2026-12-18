# Change the model and effort

Effort controls how long Claude thinks. It replaces most prompt wording such as "think step by step."

Fable 5.2, Opus 5.5, Sonnet 5.5, and Haiku 5.5 default to `medium`, which is enough for everyday feature work with clear scope.

| Effort | Use for |
|---|---|
| `low` | Brainstorming, first sketch, rename across a few files |
| `medium` | Normal feature work |
| `high` / `xhigh` | Bugs in unfamiliar code, flaky tests, schema changes with many readers |
| `max` | Hard unattended problem such as a security audit; overthinking on ordinary tasks |

Use `/effort` in a session. For one tricky message, put `ultrathink` in that prompt instead.

## Models

- Opus 5.5 is the default and handles most coding well.
- Sonnet costs less on routine work.
- Fable 5.2 is available with `/model fable`.
- Haiku is a good fit for simple subagent jobs.

Raise effort when getting it right depends on easy-to-miss cases (more edge cases checked, more self-verification, more time and tokens). Lower it when you review each result anyway. `ultrathink` affects one turn without changing the setting. Full list per plan and provider: model configuration docs.
