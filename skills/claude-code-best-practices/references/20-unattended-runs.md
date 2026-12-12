# Prepare an unattended run

Before leaving Claude alone, answer five questions for the specific task:

1. Does it know what done looks like? A goal, a spec file, or a failing test.
2. Can it check its own work? Tests, a `Stop` hook, a review step.
3. What may it touch? Permission rules, `dontAsk`, sandbox, worktree, one branch.
4. What stops it? `--max-turns`, `--max-budget-usd`, a spend limit.
5. Where does the result go, and who signs off? A PR, comment, or summary, then a human approves the merge or deploy.

The parts that stay with you are starting the run, defining done for this task, and approving the irreversible result.
