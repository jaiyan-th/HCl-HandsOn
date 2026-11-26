# Question 9 – Moving from HTTPS to SSH

**Level:** Hard

## Question

Rahul keeps being asked for credentials when pushing to GitHub over HTTPS, and GitHub no longer accepts his account password for Git operations. His team lead asks him to set up SSH authentication. His payroll repository currently uses `https://github.com/rahul/payroll.git` as `origin`.

Write the commands to:

- Generate an ed25519 SSH key pair with the comment `rahul@example.com`.
- Start the SSH agent and add the new private key to it.
- Display the public key for copying into GitHub account settings.
- Test the SSH connection to GitHub.
- Change `origin` to `git@github.com:rahul/payroll.git` and verify the change.

Assume a Linux or macOS terminal, the default key location, and Rahul will paste the public key into GitHub himself.

**Expected result:** A key pair is created and loaded, the public key is displayed, the GitHub test succeeds, and `origin` uses the SSH URL.

## Answer

Run the following in a Linux or macOS terminal. When prompted, use the default key location and choose a passphrase if desired:

```bash
ssh-keygen -t ed25519 -C "rahul@example.com"
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
cat ~/.ssh/id_ed25519.pub
```

Add the displayed public key to Rahul's GitHub account, then test authentication and change the repository remote:

```bash
ssh -T git@github.com
git remote set-url origin git@github.com:rahul/payroll.git
git remote -v
```

GitHub may report that shell access is unavailable after successful authentication; that message is expected.
