# Tell Claude what it can't see

Claude can read the repository. Write down only what is not in the repo or what would be rediscovered every session.

## Include

- Decisions made in meetings.
- Deploy and release processes that live in someone's head.
- Environment variables and services needed for integration tests.
- A file or directory that looks unused but is live.
- A pattern that is widespread but must not be copied.
- Anything you have already corrected twice.

## Exclude

- File layout, framework, and conventions Claude can infer.
- Generic engineering advice.
- Long explanations of code that is already readable.

## Test

1. Could Claude find this by reading the code?
2. Would it actually go and look?

If both answers are yes, leave it out.
