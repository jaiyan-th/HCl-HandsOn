# Question 20 – Release Week: Feature Branch to Production

**Level:** Hard

## Question

A team of three is preparing a release of its invoicing system. Build the invoice feature on its own branch and deliver it to `main`. While you work, a teammate pushes a change to `main` that edits the same lines of `invoice.c`, so a conflict will occur. The team wants a visible merge commit, and the finished branch removed afterward.

Starting state: local `main` is up to date with `origin/main`; the remote is `origin`; you have permission to push.

Write the commands, in order, to:

- Create and switch to `feature/invoice`, then commit your changes to `invoice.c` with the message `Add invoice generation`.
- Fetch the latest changes and merge `origin/main` into `feature/invoice`.
- Resolve the conflict in `invoice.c` by keeping both changes, stage the file, and complete the merge.
- Push `feature/invoice` to `origin`.
- Switch to `main`, merge `feature/invoice` with a merge commit, and push `main`.
- Delete `feature/invoice` locally and on `origin`.

**Expected result:** `main` on `origin` contains the invoice feature with a merge commit, the conflict is resolved, and `feature/invoice` no longer exists locally or remotely.

## Answer

Create the feature branch, make the changes to `invoice.c`, and commit them:

```bash
git switch -c feature/invoice
git add invoice.c
git commit -m "Add invoice generation"
```

Fetch the teammate's latest changes and merge `origin/main` into the feature branch:

```bash
git fetch origin
git merge origin/main
```

Edit `invoice.c` to remove the conflict markers and preserve both the feature and teammate changes. Then stage the resolution and finish the merge:

```bash
git add invoice.c
git commit -m "Merge origin/main into feature/invoice"
git push -u origin feature/invoice
```

Update local `main`, merge the feature with a visible merge commit, and publish it:

```bash
git switch main
git pull --ff-only origin main
git merge --no-ff -m "Merge feature/invoice into main" feature/invoice
git push origin main
```

After the merge is published, delete the local and remote feature branches:

```bash
git branch -d feature/invoice
git push origin --delete feature/invoice
```
