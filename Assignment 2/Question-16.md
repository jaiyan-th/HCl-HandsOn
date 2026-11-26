# Question 16 – Cancelling a Risky Merge

**Level:** Medium

## Question

A developer starts merging `feature/payment` into `main`, and Git reports conflicts in `cart.c`, `payment.c`, and `orders.c`. The team lead announces that the payment feature is not ready for release and must not be merged. The developer has not edited any conflicted files.

Write the commands to:

- List only the files currently in conflict.
- Cancel the merge and return to the state before it started.
- Verify that the working directory is clean.

Assume the current branch is `main` and the merge is still in progress.

**Expected result:** The merge is cancelled, `main` returns to its earlier commit, and status reports a clean working directory.

## Answer

List only conflicted files, abort the merge, and verify the clean working tree:

```bash
git diff --name-only --diff-filter=U
git merge --abort
git status
```
