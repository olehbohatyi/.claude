# Brainstorm with Claude first

When the requirements are unclear, ask Claude to interview you before writing code.

```text
I want to add rate limiting to the public API but haven't thought it through yet.
Interview me until you could write the spec, then write it to SPEC.md.
```

Claude should ask multiple-choice questions about unresolved parts: per-user versus per-key limits, behavior over the limit, and what is out of scope.

## After the interview

1. Review `SPEC.md`.
2. Start a fresh session to build from the spec.
3. Use the same file later for review against requirements.
