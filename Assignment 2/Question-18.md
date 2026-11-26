# Question 18 – Conflict in the Middle of a Rebase

**Level:** Hard

## Question

Ishita is rebasing `feature/discount` onto `main`. Git stops with a conflict in `pricing.c`: `main` changed the discount to 10 and her branch changed it to 15. The business team confirmed the correct value is 15.

Write:

- The final content of the conflicting line in `pricing.c`.
- The commands to mark the conflict resolved and continue the rebase.
- The command to cancel the whole rebase and return to the pre-rebase state.

Assume the rebase is paused with `pricing.c` as the only conflicted file.

**Expected result:** `pricing.c` contains the 15 percent rate, the rebase finishes, and the abort command is provided.

## Answer

Resolve the conflict by leaving this line in `pricing.c` and removing the conflict markers:

```c
#define DISCOUNT_RATE 15
```

Stage the resolution and continue the rebase:

```bash
git add pricing.c
git rebase --continue
```

To cancel the rebase instead and return to the state before it began:

```bash
git rebase --abort
```
