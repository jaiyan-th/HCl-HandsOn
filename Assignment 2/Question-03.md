# Question 3 – Committing Only the Finished Work

**Level:** Easy

## Question

Divya is working on an attendance tool. She has finished the attendance report, but her personal file `notes.txt` contains rough ideas that she does not want in the project history yet.

Working-tree state:

| File | Status |
|---|---|
| `attendance.py` | Modified |
| `report.py` | New (untracked) |
| `notes.txt` | Modified |

Write the Git commands to:

- Stage only `attendance.py` and `report.py`.
- Commit them with the message `Add attendance report`.
- Check the status to confirm that `notes.txt` is still modified but not committed.

Assume all three files are in the project root and `notes.txt` is already tracked.

**Expected result:** The commit contains only `attendance.py` and `report.py`; `notes.txt` remains modified and unstaged.

## Answer

```bash
git add attendance.py report.py
git commit -m "Add attendance report"
git status
```

`notes.txt` remains modified and unstaged.
