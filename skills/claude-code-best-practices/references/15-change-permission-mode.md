# Change the permission mode

| Mode | Behavior | Use when |
|---|---|---|
| Manual | You approve every edit and non-read-only command | High-risk work, pair review |
| Auto | Routine actions run; a classifier blocks risky ones | Default interactive work |
| `bypassPermissions` | Approves everything not denied | Disposable container only |

Interactive terminal and VS Code sessions start in auto mode. Auto mode blocks things like `curl | bash`, production deploys, force pushes, sensitive data exfiltration, and actions that look driven by content Claude read.

When auto mode blocks something, it appears under **Recently blocked** in `/permissions`. After three consecutive blocks or twenty total, auto mode pauses and asks you.

## Tuning

- Say "don't push until I've reviewed" to add a block signal, but put durable rules in deny rules.
- Add trusted infrastructure to `autoMode.environment` and routine actions to `autoMode.allow` in `~/.claude/settings.json`. Entries are plain English, not patterns. `/auto-mode-setup` can draft the `environment` part from your project and recent sessions.
- `autoMode` must live in `~/.claude/settings.json`. The classifier ignores it in project settings.
- Keep `"$defaults"` in every list so built-in rules remain.
- `Shift+Tab` cycles permission modes. `claude --permission-mode manual` starts in manual.
- `/fewer-permission-prompts` builds an allowlist from recent read-only calls.

```json
{
  "autoMode": {
    "environment": [
      "$defaults",
      "Source control: github.com/example-org and every repo under it",
      "Trusted internal domains: *.internal.example.com"
    ],
    "allow": [
      "$defaults",
      "Deploying to the staging namespace is fine, it is isolated from production and resets nightly"
    ]
  }
}
```

Without `"$defaults"` your entries can replace the built-ins: context in `environment`, exceptions in `allow`, and the blocks on force pushes and production deploys in `soft_deny`.

A stated boundary like "don't push until I've reviewed" is treated as a block signal, but it is a model reading the transcript and can be lost when the conversation compacts. Durable rules go in deny rules. Auto mode is not a "never" mechanism.
