# Question 13 – Merging a Finished Feature in a Straight Line

**Level:** Medium

## Question

The search feature is finished. Since Anitha created `feature/search` from `main`, nobody has committed anything new to `main`. The team lead wants the history to stay a single straight line with no extra merge commit.

Current history: `main` contains `C1, C2`; `feature/search` contains `C1, C2, C3, C4`.

Write the commands to:

- Switch to `main`.
- Merge `feature/search` so Git refuses if a fast-forward is not possible.
- Display the history as a one-line graph.

Assume the working directory is clean and the branches are exactly as shown.

**Expected result:** `main` moves forward to `C4` without a merge commit, and the graph is a straight line.

## Answer

```bash
git switch main
git merge --ff-only feature/search
git log --oneline --graph
```

`--ff-only` allows the straight-line fast-forward and refuses to create a merge commit if a fast-forward is not possible.
