## 1. What we were trying to achieve

We wanted a clean and secure way to:

1. Connect the Mac to GitHub without typing a password every time.
2. Clone the `Cardea-mini` repository into VS Code.
3. Work on the correct branch, not accidentally on `main`.
4. Make a small edit, commit it, and push it back to GitHub.
5. Prove that the full edit → commit → push loop works.

The final result was successful. The repository was cloned, the correct branch was selected, a test commit was made, the push initially failed because the remote was using HTTPS, the remote was changed to SSH, and the push then succeeded.

---

## 2. Simple mental model

- **Git** is the save system on the Mac.
- **GitHub** is the remote copy in the cloud.
- **`origin`** is just the nickname for the GitHub repository URL.
- **A branch** is a separate line of work. We did not want to work on `main`; we wanted `aegistheworld-building_stage`.
- **SSH key pair** works like a lock and key:
  - The **public key** is the lock. It is safe to give to GitHub.
  - The **private key** is the key. It stays on the Mac forever and is never shared.
- **HTTPS remote** asks for username/password or token. GitHub no longer supports normal password authentication for Git operations, so HTTPS caused the push failure.
- **SSH remote** uses the key pair and works without a password.

---

## 3. Starting state

Before this setup:

- The Mac had a GitHub account.
- The repository already existed on GitHub.
- VS Code was installed on the Mac.
- We wanted to use VS Code as the main editor.
- We wanted to avoid manually creating personal access tokens if possible.
- SSH was chosen because the same key can later also be useful for the RunPod server.

---

## 4. Step 1 — Create or check the SSH key on the Mac

We opened the Mac Terminal and checked whether an SSH key already existed:

```bash
ls -la ~/.ssh
```

A key pair was present. The fingerprint shown was:

```text
SHA256:XEzU12Lrs4bkQRcHM1JlqjBNpvTpY+Z7Qr3ds4RUt44 jhtradegroupltd@gmail.com
```

The important files are:

- `~/.ssh/id_ed25519` — private key. Never share.
- `~/.ssh/id_ed25519.pub` — public key. Safe to give to GitHub.

If a key does not exist, create one with:

```bash
ssh-keygen -t ed25519 -C "your-github-email@example.com"
```

Press Enter for the default location. A passphrase is optional but recommended.

Then print the public key:

```bash
cat ~/.ssh/id_ed25519.pub
```

The public key line starts with `ssh-ed25519` and ends with the email address.

---

## 5. Step 2 — Add the public key to GitHub

We added the public key to GitHub:

1. Open GitHub.
2. Click the avatar in the top-right corner.
3. Open **Settings**.
4. Open **SSH and GPG keys**.
5. Click **New SSH key**.
6. Title: `MacBook`.
7. Key type: `Authentication Key`.
8. Paste the public key line.
9. Click **Add SSH key**.
10. Confirm password or two-factor authentication if GitHub asks.

Important security rule:

- Add only `id_ed25519.pub`.
- Never add or paste `id_ed25519`.
- Never send the private key in chat, email, or any file.

---

## 6. Step 3 — First SSH test and the host key failure

We tested the GitHub SSH connection:

```bash
ssh -T git@github.com
```

The first attempt failed with a host key verification problem.

The important message was:

```text
The authenticity of host 'github.com' can't be established.
Are you sure you want to continue connecting (yes/no/[fingerprint])?
Host key verification failed.
```

Then this command was tried:

```bash
ssh-keygen -R github.com
```

It returned:

```text
Cannot stat /Users/jagan/.ssh/known_hosts: No such file or directory
```

### Why this failed

The Mac did not yet have `~/.ssh/known_hosts`. That file stores the trusted SSH fingerprints of servers. Because the folder or file was missing, the first connection could not be saved properly.

This was not a problem with the GitHub public key. It was a problem with the Mac not knowing GitHub’s host fingerprint yet.

### How it was fixed

We created the `.ssh` directory and the `known_hosts` file:

```bash
mkdir -p ~/.ssh && chmod 700 ~/.ssh && touch ~/.ssh/known_hosts && chmod 600 ~/.ssh/known_hosts
```

Then we added GitHub’s host keys:

```bash
ssh-keyscan -t rsa,ecdsa,ed25519 github.com 2>/dev/null >> ~/.ssh/known_hosts
```

Then we tested again:

```bash
ssh -T git@github.com
```

The successful output was:

```text
Hi aegistheworld! You've successfully authenticated, but GitHub does not provide shell access.
```

This is the correct success message. GitHub does not provide shell access, so that part is normal.

---

## 7. Step 4 — Clone the repository into VS Code

We opened VS Code on the Mac.

We used the Command Palette:

1. Press `Cmd + Shift + P`.
2. Type `Git: Clone`.
3. Choose `Git: Clone`.
4. Paste the repository SSH URL.

The SSH URL format was:

```text
git@github.com:aegistheworld/Cardea-mini-learning-state-dependent-trust-in-an-imagined-future.git
```

Then:

1. Choose a local folder on the Mac.
2. Click **Select Repository Location**.
3. When VS Code asked whether to open the cloned repository, click **Open**.

The repo appeared in the VS Code Explorer sidebar with:

- `LICENSE`
- `README.md`

The bottom-left corner showed the current branch.

---

## 8. Step 5 — The branch problem

The repository initially opened on the `main` branch.

That was not the branch we wanted. We wanted the working branch:

```text
aegistheworld-building_stage
```

The branch was selected from the bottom-left branch selector in VS Code.

The branch selector runs the Git checkout operation behind the scenes. It changes the repository’s current branch for this local copy.

We verified the branch with:

```bash
git branch
```

The current branch has an asterisk `*` in front of it.

We also checked:

```bash
git status
```

The desired state was:

```text
On branch aegistheworld-building_stage
Your branch is up to date with 'origin/aegistheworld-building_stage'
```

This branch selection is local and persistent for this cloned repository. It remains selected after closing and reopening VS Code until another branch is chosen.

One important limitation: if a branch is new and exists only locally, it must be pushed with `-u` to create the remote tracking branch.

---

## 9. Step 6 — Test edit, commit, and push

We made a small test edit to prove that the full GitHub workflow worked.

The terminal output later showed that a test file named `hello.md` was created. The commit message was:

```text
test: verify git workflow
```

The commit output was similar to:

```text
[aegistheworld-building_stage 96079ef] test: verify git workflow
1 file changed, 1 insertion(+)
create mode 100644 hello.md
```

This proved that Git on the Mac could create a commit.

---

## 10. Step 7 — The first push failure

The first push command was:

```bash
git push
```

It failed with:

```text
remote: Invalid username or token. Password authentication is not supported for Git operations.
fatal: Authentication failed for 'https://github.com/aegistheworld/Cardea-mini-learning-state-dependent-trust-in-an-imagined-future.git/'
```

### Root cause

The repository remote named `origin` was still using the HTTPS URL:

```text
https://github.com/aegistheworld/...
```

Git tried to authenticate with HTTPS. GitHub does not allow normal password authentication for Git operations anymore, so the push failed.

The SSH key was already working. The problem was the remote URL, not the key.

### How it was fixed

We changed the remote URL from HTTPS to SSH:

```bash
git remote set-url origin git@github.com:aegistheworld/Cardea-mini-learning-state-dependent-trust-in-an-imagined-future.git
```

Then we checked the remote:

```bash
git remote -v
```

The remote lines must start with:

```text
git@github.com:
```

and must not start with:

```text
https://github.com/
```

Then we pushed the working branch and set the upstream:

```bash
git push -u origin aegistheworld-building_stage
```

This succeeded.

The `-u` is important the first time because it tells Git to remember that the local branch tracks the remote branch.

After that, normal `git push` works without repeating the branch name.

---

## 11. Final verified GitHub state

Final state:

- SSH key on Mac works.
- Public key is added to GitHub.
- GitHub SSH test returns `Hi aegistheworld!`.
- Repository is cloned locally.
- Correct branch is selected: `aegistheworld-building_stage`.
- Remote `origin` uses SSH, not HTTPS.
- Test commit exists: `test: verify git workflow`.
- Push to GitHub succeeded.
- Branch tracks the remote branch after `git push -u`.

A clean final check is:

```bash
git branch
git status
git remote -v
```

Expected:

- `* aegistheworld-building_stage`
- `Your branch is up to date with 'origin/aegistheworld-building_stage'`
- `nothing to commit, working tree clean`
- `origin` points to `git@github.com:aegistheworld/...`

---

## 12. Daily workflow after setup

After setup, every code change follows this routine:

```bash
git status
git add .
git commit -m "short description of change"
git push
```

Meaning:

- `git status` — see what changed.
- `git add .` — stage all changed files.
- `git commit -m "..."` — save a snapshot with a message.
- `git push` — upload to GitHub.

Verify after pushing:

```bash
git status
```

Expected:

```text
On branch aegistheworld-building_stage
Your branch is up to date with 'origin/aegistheworld-building_stage'
nothing to commit, working tree clean
```

---

## 13. What broke, why it broke, and how it was fixed

| Problem | What we saw | Root cause | Fix |
|---|---|---|---|
| Host key verification failed | `Host key verification failed` | `~/.ssh/known_hosts` did not exist | Created `.ssh`, created `known_hosts`, added GitHub keys with `ssh-keyscan` |
| `ssh-keygen -R github.com` failed | `Cannot stat .../known_hosts: No such file or directory` | The file did not exist yet | Create the file first |
| Clone opened on `main` | Bottom-left showed `main` | Git clone checked out the default branch | Selected `aegistheworld-building_stage` from VS Code branch selector |
| Push failed | `Password authentication is not supported` | `origin` remote was HTTPS | Changed remote URL to SSH with `git remote set-url` |
| First push needed branch name | Needed `git push -u origin branch` | New local branch had no upstream | Used `git push -u origin aegistheworld-building_stage` |

---

## 14. Limitations and lessons

1. **Do not use HTTPS remotes for this setup.** HTTPS caused the password/token failure. Use SSH.
2. **The private key never leaves the Mac.** Only the `.pub` file goes to GitHub.
3. **`ssh-keygen -R` fails if `known_hosts` does not exist yet.** That is expected. Create the file first.
4. **GitHub “does not provide shell access” is normal.** The SSH test is still successful if it prints `Hi username!`.
5. **Always check the branch before committing.** Committing on `main` is a common mistake.
6. **The first push of a new branch needs `-u`.** Later pushes can be plain `git push`.
7. **`git status` is the safety check.** If it does not show the correct branch and clean state, stop and fix before continuing.
8. **Commit messages should describe the change.** Do not use meaningless messages.
9. **VS Code branch selector is convenient but verify with `git branch`.** The asterisk must be on the intended branch.
10. **The repository is for code and documentation.** Large datasets, checkpoints, and big binary files should not be committed to Git without a proper plan.

---

## 15. Final checklist for File 1

- [x] SSH key exists on Mac.
- [x] Public key added to GitHub.
- [x] `ssh -T git@github.com` returns `Hi aegistheworld!`.
- [x] Repository cloned into VS Code.
- [x] Correct branch selected: `aegistheworld-building_stage`.
- [x] Remote `origin` is SSH, not HTTPS.
- [x] Test edit committed.
- [x] Test commit pushed successfully.
- [x] Branch tracks remote branch.
- [x] `git status` shows clean working tree and correct branch.

**End of File 1.**
