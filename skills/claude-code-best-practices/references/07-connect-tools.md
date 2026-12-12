# Connect the tools Claude needs

If a system has a CLI, that is usually the easiest integration. With `gh` installed and signed in, Claude can open pull requests and read review comments. Point Claude at `--help` for an unfamiliar CLI.

For systems without a CLI, use MCP:

```bash
claude mcp add --transport http notion https://mcp.notion.com/mcp
```

The server appears under `/mcp` in a session. Connected servers add tool names and instructions to context even when unused, so disable servers you do not need.

For typed languages, a code intelligence plugin lets Claude jump to definitions instead of reading many files.
