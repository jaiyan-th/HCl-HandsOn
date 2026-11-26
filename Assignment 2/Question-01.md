# Question 1 – Starting Version Control for a Billing Project

**Level:** Easy

## Question

Meera is a first-year student building a billing program in C. Her project folder `billing-app` contains three files, but the folder is not yet under version control. She wants Git to start tracking the project.

Write the Git commands to:

- Initialise a new Git repository inside `billing-app`, with `main` as the first branch.
- Display the repository status so that the three files are listed as untracked.

**Files:** `billing.c`, `utils.c`, and `README.md` are not tracked. Assume Git is installed and the terminal is already open inside `billing-app`.

**Expected result:** A new repository is created with the `main` branch, and the status lists all three files as untracked.

## Answer

```bash
git init -b main
git status
```

The status output lists `billing.c`, `utils.c`, and `README.md` as untracked.
