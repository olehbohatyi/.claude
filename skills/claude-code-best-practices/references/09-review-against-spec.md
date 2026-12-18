# Review against your spec

Write the review prompt yourself when correctness against a plan matters more than general bug hunting.

```text
Use a subagent to review the rate limiter diff against SPEC.md.
Check every requirement is implemented and the listed edge cases have tests.
Report gaps that affect correctness and skip style.
```

Keep `skip style`. A reviewer asked to find problems will always find something. Fixing every finding creates unnecessary abstraction and tests for impossible cases.

Alternative: use the `reviewer` agent from [../assets/reviewer.md](../assets/reviewer.md) (`have the reviewer compare the rate limiter against SPEC.md`). Findings come back into your session where Claude can fix them.
