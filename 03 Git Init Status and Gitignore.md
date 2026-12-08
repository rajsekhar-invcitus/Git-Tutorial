# GIT (Part 3): Init, Status and .gitignore

### Getting Started

- There are two common scenarios:
  - Having a **local project** that I want to track using Git.
  - Having an **existing remote project** (for example, on GitHub) that I want to copy to my computer and work on.

### Scenario 1: Initializing a Git Repo in a Local Folder

- Go into the project folder first (`cd`).
  - If the folder name has a space, wrap it in quotes:
    - `cd "python adv"` works.
    - `cd python adv` fails with `too many arguments`.
- Create the repository with:
  - `git init`
- What it does:
  - Creates a hidden `.git` folder inside the project. This folder **is** the repository: it stores all the history and settings.
  - Your own files are not changed.
  - The terminal prompt now shows the branch name, e.g. `(main)`.
- Check that it worked:
  - `ls` does **not** show `.git` (hidden folder).
  - `ls -la` shows `.git/`.
- Example output:
  - `Initialized empty Git repository in D:/Quant/python adv/.git/`

### Removing a Git Repo (Undoing `git init`)

- A repo is just the `.git` folder, so deleting it removes Git tracking from the project:
  - `rm -rf .git`
- Your project files stay untouched. Only the Git history and settings are deleted.
- **Warning:** this deletes **all commits and history** permanently. Never run it in a repo you care about.
- After it is removed, the `(main)` label disappears from the prompt.
- To start tracking again, run `git init` once more.

### Checking the State of a Repo: `git status`

- `git status` shows what Git currently sees in the project.
- **Before `git init`** (not a repo yet):
  - `fatal: not a git repository (or any of the parent directories): .git`
  - Meaning: Git found no `.git` folder here or in any parent folder.
  - This is also the quickest way to check whether a folder is a repo.
- **Right after `git init`** (fresh repo), the output shows:
  - `On branch main` → the current branch is `main`.
  - `No commits yet` → nothing has been saved to history.
  - `Untracked files:` → files that exist in the folder, but Git is not tracking them yet.
  - `nothing added to commit but untracked files present (use "git add" to track)` → Git is hinting that the next step is `git add`.
- **Untracked** means Git can see the file but does not record its history yet.
- In my folder, everything is untracked, including:
  - `.vscode/` (editor settings)
  - `__pycache__/` (Python's auto-generated cache)
  - These two usually should **not** be committed. A `.gitignore` file handles that (covered later).

### File States in Git (the Basic Idea)

- **Untracked:** Git sees the file, but is not tracking it.
- **Staged:** marked with `git add` to be included in the next commit.
- **Committed:** safely saved in the repository history.

### The Three Areas of Git

```text
Working Directory --(git add)--> Staging Area --(git commit)--> .git directory (Repository)
        ^                                                              |
        +------------------- checkout the project --------------------+
```

| Area | What it is |
|---|---|
| **Working directory** | Your normal folder with the files you edit |
| **Staging area** | A waiting room where you choose what goes into the next commit |
| **.git directory (repository)** | Where committed snapshots are stored permanently |

- **Stage** = move changes from the working directory to the staging area (`git add`).
- **Commit** = move staged changes into the repository (`git commit`).
- **Checkout** = bring a version from the repository back into the working directory.
- `git status` shows what is in the working directory and the staging area.

### Ignoring Files: `.gitignore`

- `.gitignore` is a plain text file that lists files and folders Git should **ignore** (never track, never show as untracked).
- Use it for things that should not be in history:
  - Auto-generated files (e.g. `__pycache__/`, `*.pyc`)
  - Editor or OS files (e.g. `.vscode/`, `.DS_Store`)
  - Secrets (e.g. `.env`, API keys)
  - Large or temporary files
- It lives in the project's root folder, and is itself committed so the rule is shared with everyone.

#### Creating it

- `touch .gitignore` creates an **empty** file (0 bytes in `ls -la`).
- Then open it in an editor, add patterns (one per line) and **save**.
- Example:

```ignore
# .gitignore
.DS_Store
.project
*.pyc
```

#### Pattern Rules

- `#` starts a comment.
- One pattern per line.
- `*` is a wildcard: `*.pyc` ignores every file ending in `.pyc`.
- A trailing `/` means a folder: `__pycache__/` ignores that folder.
- `!` negates a pattern: `!keep.pyc` un-ignores that file.

#### What Happened in My Folder

- Before `.gitignore` had `*.pyc`:
  - `git status` listed `__pycache__/` as untracked.
- After `*.pyc` was saved in `.gitignore`:
  - `__pycache__/` disappeared from the untracked list, because it only contains `.pyc` files.
  - `.gitignore` itself appeared as untracked (it is a normal file that needs committing).
- `.vscode/` is still untracked, because no rule covers it yet.

#### A Better `.gitignore` for Python on Windows

- `.DS_Store` is for macOS and `.project` is for Eclipse, so neither matters for my setup.
- A more useful version:

```ignore
# Python
__pycache__/
*.pyc

# Editor settings
.vscode/

# Secrets
.env
```

#### Important Notes

- `.gitignore` only affects files Git is **not tracking yet**.
- If a file was already committed, ignoring it later does nothing. Untrack it first:
  - `git rm --cached <file>`
- Ignored files are not deleted. They stay on disk; Git just does not see them.

#### Common Mistake: Missing `*` in Extension Patterns

- A pattern with no `*` matches a file or folder with **exactly that name**.
  - `.pyc` only ignores something literally named `.pyc`. It does **not** ignore `notes.pyc`.
  - `.pdf` does **not** ignore PDF files.
- To ignore all files with an extension, put `*` in front:
  - `*.pyc`
  - `*.pdf`
- Folder names do not need `*`:
  - `__pycache__/`
  - `.vscode/`
- Test it: create a PDF, run `git status`, and check that the file does **not** appear.
- After changing `.gitignore`, run `git add .gitignore` again. A file staged earlier keeps its old content until it is re-added.

### Does the Order of `git init` and `.gitignore` Matter?

- **No.** Both orders work:
  - `git init` first, then create `.gitignore`
  - create `.gitignore` first, then `git init`
- `git init` only creates the hidden `.git` folder. It does not read or change `.gitignore`.
- `.gitignore` is just a normal file that Git reads whenever it checks the folder (`git status`, `git add`).
- What **does** matter: the rules must be in `.gitignore` **before** you run `git add` and `git commit`, so ignored files never enter history.
- Check that the file is named correctly:
  - It must be `.gitignore` **with the leading dot**.
  - `gitignore` (no dot) does nothing.
  - Verify with `ls -la`.

### Warning: "LF Will Be Replaced by CRLF"

```text
warning: in the working copy of 'file.py', LF will be replaced by CRLF the next time Git touches it
```

- It is **only a warning**, not an error. Nothing is broken.
- Linux and Mac end lines with **LF**; Windows uses **CRLF**. Git on Windows (`core.autocrlf=true`) converts between them so teammates on other systems get clean files.
- You can ignore it. Check the setting with `git config core.autocrlf`.

### Quick Reference

| Command / Pattern | Purpose |
|---|---|
| `cd "folder name"` | Enter the project folder (quotes if it has spaces) |
| `ls -la` | List all files, including hidden ones like `.git` and `.gitignore` |
| `git init` | Start tracking the current folder with Git |
| `rm -rf .git` | Remove Git tracking (deletes all history) |
| `git status` | Show branch, untracked files, staged files and changes |
| `touch .gitignore` | Create an empty `.gitignore` file |
| `*.pyc` / `__pycache__/` / `# text` | Ignore an extension / a folder / comment line |
| `git rm --cached <file>` | Stop tracking an already-committed file |
| `git status` after adding rules | Check the rules work (ignored files should not appear) |

---
*Previous: Part 2 (config). Next: Part 4 (add, commit, log, diff).*
