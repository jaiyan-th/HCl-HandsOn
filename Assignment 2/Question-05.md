# Question 5 – Publishing a Local Project to GitHub

**Level:** Medium

## Question

Karthik has been building a library management app on his laptop. His local repository `library-app` already has three commits on the `main` branch. He has created an empty GitHub repository at `git@github.com:karthik/library-app.git` and wants to upload his work.

Current state: local `main` has three commits and no remote is configured.

Write the Git commands to:

- Connect the local repository to GitHub using the remote name `origin`.
- Push `main` and set it as the upstream branch.
- List the configured remotes to verify the connection.

Assume the terminal is inside `library-app` and Karthik can authenticate with GitHub.

**Expected result:** The commits appear on GitHub, `main` tracks `origin/main`, and the remote list shows `origin` for fetch and push.

## Answer

Run these commands from inside `library-app`:

```bash
git remote add origin git@github.com:karthik/library-app.git
git push -u origin main
git remote -v
```

The `-u` option sets `origin/main` as the upstream for the local `main` branch.
