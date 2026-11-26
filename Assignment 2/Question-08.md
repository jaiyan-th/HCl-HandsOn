# Question 8 – A Password Was Already Committed

**Level:** Medium

## Question

Rahul committed and pushed `config.env`, which contains a database password. After noticing, he added `config.env` to `.gitignore`, but Git status still reports changes to it whenever he edits it. He must stop Git from tracking the file while keeping the local copy because the app needs it.

Write the Git commands to:

- Remove `config.env` from tracking without deleting the local file.
- Commit with the message `Stop tracking config.env` and push the change.
- In one or two sentences, explain why `.gitignore` alone did not stop Git tracking it.
- In one sentence, state what Rahul should do about the pushed password.

Assume the remote is `origin`, the branch is `main`, and the terminal is inside the project folder.

**Expected result:** The file is untracked but remains on disk; an explanation and recommended password action are provided.

## Answer

Remove the file from Git's index while retaining the local copy, commit, and push:

```bash
git rm --cached config.env
git commit -m "Stop tracking config.env"
git push origin main
```

`.gitignore` prevents matching untracked files from being added, but it does not stop tracking a file that is already in the repository. Rahul should immediately rotate or revoke the exposed password; removing the file from the latest commit does not erase it from prior history.
