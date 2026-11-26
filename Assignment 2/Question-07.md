# Question 7 – Keeping Passwords and Build Files Out of Git

**Level:** Medium

## Question

A team is building a C application. The project contains source files, a configuration file with the database password, a build folder created by the compiler, and log files. Only the source files should be shared. The auditors still need `audit.log` tracked.

| Path | Should Git track it? |
|---|---|
| `main.c`, `utils.c` | Yes |
| `config.env` (contains the DB password) | No |
| `build/` (compiler output) | No |
| `debug.log`, `error.log` | No |
| `audit.log` | Yes (exception) |

Write the `.gitignore` contents and Git commands to:

- Check the status, confirming only `main.c`, `utils.c`, `audit.log`, and `.gitignore` appear as untracked.
- Stage and commit those files with the message `Add source files and gitignore`.

Assume the repository is initialized, nothing has been committed, and the listed files exist in the project root.

**Expected result:** `config.env`, `build/`, `debug.log`, and `error.log` do not appear in status; `audit.log` is committed with the source files.

## Answer

Put the following in the root `.gitignore`:

```gitignore
/config.env
/build/
/*.log
!/audit.log
```

The exception keeps the root `audit.log` visible to Git while other root-level log files are ignored. Then check the result, stage the intended files, and commit:

```bash
git status --short
git add .gitignore main.c utils.c audit.log
git commit -m "Add source files and gitignore"
```
