# Start runs on a schedule or an event

A run cannot decide to start. You, a timer, or an event must start it.

## Inside a session

`/loop` repeats a prompt on an interval:

```text
/loop 15m check CI on this branch, and if it's red pull the failing job's log, fix it and push
```

Each run is another turn in the same session. Do not leave a loop running in a long conversation.

## While your laptop is closed

`/schedule` creates a cloud scheduled task. Use it for recurring maintenance, dependency updates, or checks that should run outside your machine.

For event-driven runs, trigger `claude -p` from CI, a git hook, or a webhook handler. Give the run explicit tools, a turn or budget cap, and a place to report the result.

## Cloud scheduled tasks

- `/schedule` needs a claude.ai login, not an API key.
- Triggers: a timer, a GitHub event (ask Claude to add it), or an API trigger at claude.ai/code/routines.
- Before leaving one running, protect `main` with a GitHub branch rule the task cannot bypass, and watch the first few runs.
