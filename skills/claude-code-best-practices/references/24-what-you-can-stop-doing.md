# What you can stop doing

Each of these was good advice for older models. Current models made them unnecessary. Check the skill, `CLAUDE.md`, and prompts for leftovers.

| Old advice | Why it is gone |
|---|---|
| Manage the context window aggressively | Most current models have a 1M-token window and compact automatically. `/clear` between tasks is still worth it: focused context gives better answers and costs less. |
| IMPORTANT / ALL CAPS on lines Claude misses | Current models follow plainly worded lines; emphasis makes them over-apply the rule. A rule that cannot bend belongs in a hook or deny rule. A line lost in a long file means the file is too long. |
| Subagents to protect your context | Running out of context is rare. Subagents still pay off for parallel work, noisy output, and independent review, but each costs extra tokens. |
| Delegate to a subagent for a better answer | Same task, same model: no better answer. A fresh reviewer helps because it has not seen your reasoning, which is a different thing. |
| `think hard`, `think harder`, `be thorough` | Effort level is the control. These phrases only nudge within it. `ultrathink` still works for one turn without changing the setting. |
| "Keep going", "loop until done", "don't be lazy" | Models usually continue an agreed task unprompted; such lines cause over-work. Giving a check to pass is different and still worth doing. If a run stops short, say `continue`; for unwatched runs use `/goal` or a `Stop` hook. |
| Describe architecture and file layout in `CLAUDE.md` | Claude reads the repo itself. Write only what is not in it. |

If other advice starts to feel like busywork, it probably belongs in this table too.
