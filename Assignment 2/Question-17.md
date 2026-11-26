# Question 17 – Rebasing a Feature onto the Latest main

**Level:** Hard

## Question

Naveen created `feature/profile` from `main` two days ago. Since then, teammates have added two commits to `main`. Team policy requires every feature branch to be rebased onto the latest `main` before merging, so final history stays linear. `feature/profile` has not been pushed.

Current history: `main` contains `C1, C2, C3, C4`; `feature/profile` contains `C1, C2, P1, P2`.

Write the commands to:

- Switch to `feature/profile` and rebase it onto `main`.
- Display the one-line history to confirm `P1` and `P2` now sit after `C4`.
- Switch to `main` and merge `feature/profile` with a fast-forward.

Assume no conflicts, a clean working directory, and local `main` is up to date.

**Expected result:** The history on `main` is a straight line: `C1, C2, C3, C4, P1, P2` (with rebased copies of `P1` and `P2`).

## Answer

Rebase the feature branch onto local `main`, inspect the graph, and fast-forward `main`:

```bash
git switch feature/profile
git rebase main
git log --oneline --graph --decorate
git switch main
git merge --ff-only feature/profile
```
