# Question 2 – Configuring Identity and Making the First Commit

**Level:** Easy

## Question

Arjun has just installed Git on a new laptop and created a repository for his college website. The folder contains `index.html` and `style.css`. Git does not yet know his name and email, so his commits would not carry the correct author details.

Write the Git commands to:

- Set the user name to `Arjun Kumar` and the email to `arjun@example.com` for every repository on this computer.
- Stage both files.
- Create the first commit with the message `Add initial landing page`.

Assume the repository is already initialised and the terminal is inside the project folder.

**Expected result:** One commit containing both files is created, and it records Arjun Kumar as the author.

## Answer

Run these commands from inside the initialized repository:

```bash
git config --global user.name "Arjun Kumar"
git config --global user.email "arjun@example.com"
git add index.html style.css
git commit -m "Add initial landing page"
```

The global settings apply to repositories on this computer unless a repository-specific setting overrides them.
