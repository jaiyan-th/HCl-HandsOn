# Question 10 – Fixing the Last Commit Before Pushing

**Level:** Hard

## Question

Sneha committed her login page with the message `Add loginn page`. She then noticed a spelling error and forgot to include `login.css`. The commit is still only on her laptop and has not been pushed. The typo commit is the latest commit on `main`; `login.css` is new and untracked.

Write the Git commands to add `login.css` to the last commit and correct its message to `Add login page`, without creating a new commit, then show the history to verify.

In one or two sentences, explain why this approach should not be used on a commit already pushed to a shared branch.

**Expected result:** The latest commit contains `login.css`, has the corrected message, and remains the only commit above the prior commit.

## Answer

Add the missing file to the existing latest commit, replace its message, and verify the recent history:

```bash
git add login.css
git commit --amend -m "Add login page"
git log --oneline -2
```

Amending rewrites the commit's identity and hash. Avoid doing this to a commit already pushed to a shared branch because teammates may have based work on the original commit, and rewriting it would require a coordinated history rewrite.
