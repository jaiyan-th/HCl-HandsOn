# Question 11 – Building a Feature Without Touching main

**Level:** Easy

## Question

Anitha's team keeps `main` stable at all times. She has been asked to build a search feature for the team's shopping app. She needs a separate line of work where she can commit freely without affecting `main`.

Write the commands to:

- Create and switch to a branch named `feature/search` in a single command.
- Confirm the current branch.
- List all local branches.

Assume the repository is clean and the current branch is `main`.

**Expected result:** `feature/search` is created and checked out; the branch list shows it and `main`, with `feature/search` current.

## Answer

```bash
git switch -c feature/search
git branch --show-current
git branch
```
