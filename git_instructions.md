# Using Git Safely in This Course (A Pull-Only Workflow)

This repository is **read-only for students**. You have read-only access through the che-computing organization team, so any push attempts will be rejected by GitHub.

You will **pull updates from the instructor**, but you will **not push changes back** to this repository. Your work will be done locally on your machine.

---

## 1. Initial setup (one time)

Clone the course repository:
```bash
git clone https://github.com/che-computing/che-computing.git
cd che-computing
```

Check repository status at any time:
```bash
git status
```

---

## 2. Pulling updates from the instructor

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

## 3. Where to put your work

Only modify files in your **assigned student directory**, for example:
```text
students/<your-name>/
```

Instructor updates will **never** modify student directories.  
If you edit instructor files, conflicts may occur during `git pull`.

---

## 4. Saving your work locally (strongly recommended)

Even though you will not push changes, you should still commit locally:
```bash
git add .
git commit -m "work on assignment 2"
```

Local commits protect your work and make recovery easy.

---

## 5. If `git pull` refuses to run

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

## 6. Commands you should NOT use

These commands can permanently delete work:
```bash
git reset --hard
git clean -fd
git checkout -- .
```

Do **not** use them unless explicitly instructed.

---

## 7. If something goes wrong

Run:
```bash
git status
```

Do not panic. Git is designed to prevent data loss.  
Ask for help **before** running destructive commands.

---

## Key takeaway

- The repository is **read-only** (push attempts will be rejected)
- `git pull` is safe
- Git will not overwrite your work without warning
- Commit locally to protect your work
- Only edit files in the `students/` directory
