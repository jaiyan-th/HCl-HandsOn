# Question 4 – Joining a Team by Cloning the Repository

**Level:** Easy

## Question

Priya has joined the TechSoft team. The company stores its inventory project on GitHub at `https://github.com/techsoft/inventory-system.git`. She wants a local copy on her laptop, in a folder named `inventory` instead of the default folder name.

Write the Git commands to:

- Clone the repository into a local folder named `inventory`.
- Move into that folder.
- Show the commit history with one line per commit.

Assume Git is installed and Priya has permission to read the repository.

**Expected result:** The repository is cloned into the `inventory` folder, and the short commit history is displayed.

## Answer

```bash
git clone https://github.com/techsoft/inventory-system.git inventory
cd inventory
git log --oneline
```
