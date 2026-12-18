# Run Claude from a script

`claude -p "prompt"` runs once and exits. This is how Claude Code fits into CI, git hooks, and shell loops.

## Useful flags

- `--bare` skips repo and home hooks, skills, MCP servers, and `CLAUDE.md`. Set `ANTHROPIC_API_KEY`, an `apiKeyHelper`, or cloud credentials.
- `--append-system-prompt`, `--mcp-config`, `--settings` pass in what the run needs. Hooks passed with `--settings` do not run under `--bare`.
- `--allowedTools` pre-approves tools.
- `--permission-mode dontAsk` refuses most other calls.
- `--output-format json` returns one result object; `stream-json --verbose` streams events.

```bash
for file in $(cat files.txt); do
  claude --bare -p "Migrate $file to the new logger API and commit. Reply OK or FAIL." \
    --allowedTools "Read,Edit,Bash(git add *),Bash(git commit *)" \
    --permission-mode dontAsk \
    --max-turns 20
done
```

Test on three files first, fix the prompt, then run the rest. Auto mode also works with `-p` via `--permission-mode auto`.

In `-p` mode with `--permission-mode auto`, a classifier block denies that one action and Claude carries on. Repeated blocks do not pause the run as they do in a terminal. Read the repeated-block thresholds in the permission-modes docs before relying on it.
