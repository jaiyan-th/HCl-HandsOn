# Question 15 – Resolving a Merge Conflict in the Website Title

**Level:** Medium

## Question

Vikram changed the page title in `index.html` directly on `main`. At the same time, Lakshmi changed the same line on her branch `feature/footer`. When Vikram tries to merge her branch, Git reports a conflict. The team agrees the final title must be `TechSoft Student Portal`.

Write:

- The command that starts the merge and the command that lists conflicted files.
- The final content of the conflicting line in `index.html`.
- The commands to mark the file resolved and complete the merge.

Assume Vikram is on `main`, the merge is with `feature/footer`, and `index.html` is the only conflicted file.

**Expected result:** Conflict markers are removed, the agreed title remains, and the merge is completed with a merge commit.

## Answer

Start the merge and list the conflicted paths:

```bash
git merge feature/footer
git diff --name-only --diff-filter=U
```

Replace the conflicting title and remove all conflict markers. The final line in `index.html` is:

```html
<title>TechSoft Student Portal</title>
```

Stage the resolved file and complete the merge:

```bash
git add index.html
git commit -m "Merge feature/footer into main"
```
