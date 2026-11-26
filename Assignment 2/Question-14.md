# Question 14 – Merging Parallel Work with a Merge Commit

**Level:** Medium

## Question

Two developers worked in parallel. Vikram added new commits directly to `main`, while Lakshmi built a reports module in `feature/reports`. They edited different files, so no conflict is expected. The team wants a separate merge commit visible in history.

After common ancestor `C2`, `main` has `C3` (Vikram's tax-calculation fix) and `feature/reports` has `C4, C5` (Lakshmi's reports module).

Write the commands to:

- Switch to `main`.
- Merge `feature/reports` and always create a merge commit with the message `Merge feature/reports into main`.
- Display the graph to confirm the merge commit.

Assume both branches exist locally, the working directory is clean, and there are no conflicts.

**Expected result:** A two-parent merge commit is created on `main`, joining the two lines of work.

## Answer

```bash
git switch main
git merge --no-ff -m "Merge feature/reports into main" feature/reports
git log --oneline --graph --decorate
```

`--no-ff` creates a merge commit even when a fast-forward would otherwise be possible.
