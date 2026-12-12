# Scope rules to one part of the codebase

Put path-specific rules in `.claude/rules/` with a `paths:` filter. They load only when Claude works in matching files.

`.claude/rules/api.md`:

```markdown
---
paths:
  - "src/api/**/*.ts"
---
- Validate request bodies with the zod schemas in src/api/schemas/, don't hand-roll checks
- Every new endpoint needs an entry in openapi.yaml, CI fails without it
```

Use this for frontend, backend, infrastructure, migrations, or any area with local conventions.
