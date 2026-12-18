# Limit access with permission rules and the sandbox

Permission rules decide what Claude may run, read, and fetch. `deny` rules hold in every permission mode, including auto and `bypassPermissions`.

```json
{
  "permissions": {
    "allow": ["Bash(pnpm tsc --noEmit)"],
    "ask": ["Bash(git push *)"],
    "deny": ["Read(./.env)", "Read(./.env.local)", "Read(./secrets/**)"]
  }
}
```

## Edges to know

- Claude Code applies `Read` rules to some Bash commands such as `cat .env`.
- The rule does not apply to a script that opens the file.
- A `WebFetch` deny rule does not stop `curl` unless the sandbox is on.

For OS-level limits, run `/sandbox`. It confines shell commands on macOS, Linux, and WSL2 and honors `Read` deny rules and `WebFetch(domain:...)` rules.

Strict sandbox mode, under `/sandbox` → **Overrides**, disables retrying a blocked command outside the sandbox. Auto mode is a classifier and can be wrong; your "never" rules belong in deny rules or hooks.

- By default Claude may still ask to retry a blocked command outside the sandbox; that goes through the normal permission flow. Strict mode turns the retry off.
- Test deny rules: ask Claude to open `.env` with the `Read` tool; the call is blocked.
- Starter file: [../assets/settings.example.json](../assets/settings.example.json).
