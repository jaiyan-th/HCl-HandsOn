# Question 6 – Push Rejected: Syncing with Teammates

**Level:** Medium

## Question

Two developers share the `main` branch of a payroll project. Sneha committed a change locally and ran `git push`, but Git rejected it because a teammate had already pushed new commits. Sneha wants to review what her teammate changed before combining it with her own work.

Write the Git commands to:

- Download the latest remote changes without merging them yet.
- Review the commits on `origin/main` that are not on local `main`.
- Merge the remote changes into local `main`.
- Push the combined result to the remote.

Assume the remote is `origin`, the current branch is `main`, and the merge completes without conflicts.

**Expected result:** Local `main` contains both developers' commits, and the push succeeds.

## Answer

Fetch remote commits without merging, review the commits not yet on local `main`, merge them, and push:

```bash
git fetch origin
git log --oneline main..origin/main
git merge origin/main
git push origin main
```
