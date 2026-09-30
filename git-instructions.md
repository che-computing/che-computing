# Git Setup and Workflow for This Course

This repository is **private** and **read-only for students**. You have been added to a team in the che-computing GitHub organization, which gives you read access. Any push attempts will be rejected by GitHub.

You will **pull updates from the instructor**, but you will **not push changes back** to this repository. Your work will be done locally on your machine.

---

## Why do I need GitHub CLI?

**Git** is the version control tool that tracks file changes and lets you download course materials.

**GitHub CLI (`gh`)** is a separate tool from GitHub that handles authentication. GitHub no longer accepts account passwords for Git operations over HTTPS — they were [deprecated in August 2021](https://github.blog/changelog/2021-08-12-git-password-authentication-is-shutting-down/). Without `gh`, you would need to manually create a personal access token and manage it yourself.

By running `gh auth login` once, you authenticate through your browser and `gh` configures Git's credentials automatically. After that, standard Git commands like `git clone` and `git pull` just work.

---

## 1. Setup for WSL users (Windows)

If you are using WSL (e.g., Ubuntu), all commands must be run inside WSL — not in PowerShell or Command Prompt.

### Install Git and GitHub CLI

```bash
sudo apt update
sudo apt install -y git gh
```

Verify installation:

```bash
git --version
gh --version
```

> **Tip:** Always work inside your Linux home directory (e.g., `~/repos`) rather than inside `/mnt/c/...`. Make sure you are running Git inside WSL, not Windows Git.

---

## 2. Setup for Mac users

The easiest way to install both Git and GitHub CLI is with [Homebrew](https://brew.sh/) (recommended):

```bash
brew install git gh
```

If you don't have Homebrew, you can install Git on its own by installing the Xcode Command Line Tools (`xcode-select --install`), but you will still need Homebrew for `gh`.

Verify installation:

```bash
git --version
gh --version
```

---

## 3. Authenticate with GitHub

This step is required before you can clone or pull from the course repository.

```bash
gh auth login
```

When prompted:

- Select **GitHub.com**
- Choose **HTTPS**
- Choose **Login with a web browser**

The CLI will display a one-time code and a URL (usually https://github.com/login/device). Open the URL in your browser, enter the code, and authorize GitHub CLI.

Verify authentication:

```bash
gh auth status
```

This only needs to be done once. After authentication, cloning and pulling should work normally.

---

## 4. Clone the course repository (one time)

```bash
git clone https://github.com/che-computing/che-computing.git
cd che-computing
```

This works because `gh auth login` (step 3) configured Git's credentials for you. If you see an authentication error, go back and complete step 3.

Check repository status at any time:

```bash
git status
```

---

## 5. Pulling updates from the instructor

Before starting work on any given day:

```bash
git pull
```

**Important:**
`git pull` does **not** silently overwrite your work.

- If you have no local changes → files update normally
- If you have local changes → Git merges or stops with a conflict
- If there is a conflict → Git tells you exactly which files need attention

Your work is preserved unless you explicitly delete it.

---

## 6. Where to put your work

Only modify files in your **assigned student directory**, for example:

```text
students/<your-name>/
```

Instructor updates will **never** modify student directories.
If you edit instructor files, conflicts may occur during `git pull`.

---

## 7. Saving your work locally (strongly recommended)

Even though you will not push changes, you should still commit locally:

```bash
git add .
git commit -m "work on assignment 2"
```

Local commits protect your work and make recovery easy.

---

## 8. If `git pull` refuses to run

If Git reports local changes or conflicts:

### Option A — Commit your work

```bash
git add .
git commit -m "save work before pull"
git pull
```

### Option B — Temporarily stash your work

```bash
git stash
git pull
git stash pop
```

---

## 9. Commands you should NOT use

These commands can permanently delete work:

```bash
git reset --hard
git clean -fd
git checkout -- .
```

Do **not** use them unless explicitly instructed.

---

## 10. If something goes wrong

Run:

```bash
git status
```

Do not panic. Git is designed to prevent data loss.
Ask for help **before** running destructive commands.

---

## Key takeaway

- The repository is **private and read-only** (push attempts will be rejected)
- You must authenticate with `gh auth login` before cloning
- `git pull` is safe — Git will not overwrite your work without warning
- Commit locally to protect your work
- Only edit files in the `students/` directory
