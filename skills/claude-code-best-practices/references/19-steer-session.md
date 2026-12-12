# Steer the session

Watch the first minute. Press `Esc` the moment Claude drifts. After two failed corrections, run `/clear` and write a better prompt instead of a third correction.

## Controls

- `Esc` stops Claude mid-action and keeps work up to that point.
- `/rewind`, or `Esc` twice on an empty prompt, rolls back code, conversation, or both.
- `/clear` starts over.
- `/btw` answers a quick question without adding to history.
- `/rename oauth-migration` names a session; `claude --resume oauth-migration` reopens it with checkpoints.
- `claude --continue` resumes the most recent session.

Checkpoints cover files edited with Claude's file tools, not files changed only by Bash. They complement git rather than replace it.
