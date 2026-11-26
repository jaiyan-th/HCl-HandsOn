# Question 12 – Renaming and Cleaning Up Branches

**Level:** Easy

## Question

A developer created a branch named `featur/login` by mistake, and it contains login work. Another branch, `feature/signup`, was merged into `main` last week and is no longer needed. Both branches exist locally, and `feature/signup` was also pushed to `origin`.

Write the commands to:

- Rename `featur/login` to `feature/login`.
- Safely delete local `feature/signup`, but only if it is fully merged.
- Delete `feature/signup` from remote `origin`.

Assume the current branch is `main` and the working directory is clean.

**Expected result:** The branch is renamed, and `feature/signup` no longer exists locally or remotely.

## Answer

From `main`, rename the misspelled branch, safely delete the merged local branch, and remove its remote counterpart:

```bash
git branch -m featur/login feature/login
git branch -d feature/signup
git push origin --delete feature/signup
```

`git branch -d` refuses to delete `feature/signup` if Git does not consider it fully merged.
