# Commands
- Install: pnpm install
- Run one test file: pnpm vitest run path/to/file.test.ts
- Typecheck: pnpm tsc --noEmit
- Lint: pnpm eslint .

# Conventions
- Use the error helpers in src/lib/errors.ts, never throw raw strings.
- src/legacy/ is still live but do not copy its patterns into new code.

# Gotchas
- Integration tests need DATABASE_URL set, see .env.example.
