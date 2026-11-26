# Question 19 – Merge or Rebase on a Shared Branch?

**Level:** Hard

## Question

The branch `feature/api` was pushed to `origin`, and two teammates, Arun and Kavya, have pulled it and are committing to it. Meanwhile `main` has moved ahead. The branch author suggests rebasing `feature/api` onto `main` and force-pushing for a cleaner history.

Decide whether to merge or rebase and justify the choice in two or three sentences. Then write the commands to bring the latest `main` into `feature/api` using the chosen approach and share the result with the team.

Assume the current branch is `feature/api`, the working directory is clean, and the remote is `origin`.

**Expected result:** The justification and commands do not rewrite commits teammates already have.

## Answer

Use a merge, not a rebase. `feature/api` is already shared and teammates may have based commits on its existing history; rebasing would rewrite those commits and force a history change for everyone. Merging preserves the shared commits and incorporates the latest `main`.

```bash
git fetch origin
git merge origin/main
git push origin feature/api
```
