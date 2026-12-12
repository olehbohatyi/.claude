# Write a specific prompt

Name the file, describe the symptom, and define what "fixed" looks like.

| Weak | Strong |
|---|---|
| "fix the login bug" | "Users report login fails after session timeout. Look at token refresh in `src/auth/`, write a failing test that reproduces it, then fix it." |
| "add a calendar widget" | "Follow the pattern in `HotDogWidget.php`. Build a calendar widget that lets users pick a month and page between years. No new libraries." |

## Hand over artifacts

- Type `@` and a path to include a file.
- Paste a screenshot of the design or error.
- Pipe command output: `cat error.log | claude -p "what's going on here"`.

## Scope words

"Think step by step" and "be thorough" are ordinary prompt text. Effort level is the main control for reasoning depth. "Be ambitious" is useful because it tells Claude the expected scope: include empty and error states, wire the save flow, add keyboard navigation, not just layout.
