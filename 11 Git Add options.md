# GIT (Part 11): The Different Forms of `git add`

Notes from Corey Schafer's Git tutorial. Behaviour described is for **Git 2.x** (2.0 and later).

### The Basics

- `git add` moves changes into the **staging area**. The word "push" is only for uploading to GitHub, so say "stage" here.
- `git status` shows what is staged, unstaged and untracked.
- `git reset` unstages **everything** (the files themselves stay as they are).
- `git add` with nothing after it does nothing. It prints `Nothing specified, nothing added.`

### The Forms Compared

| Command | New files | Modified files | Deleted files | Covers |
|---|---|---|---|---|
| `git add -A` or `--all` | Yes | Yes | Yes | The **whole repo**, even from a subfolder |
| `git add .` | Yes | Yes | Yes | The **current folder** and everything below it |
| `git add <path>` | Yes | Yes | Yes | That path (same as `git add -A <path>`) |
| `git add -u` or `--update` | **No** | Yes | Yes | The whole repo, **tracked files only** |
| `git add -u <path>` | **No** | Yes | Yes | That path only |
| `git add --no-all <path>` or `--ignore-removal <path>` | Yes | Yes | **No** | That path |
| `git add *` | Depends | Listed files | Usually **no** | Whatever the shell expands (see below) |

### `-A` (`--all`)

- Stages new, modified and deleted files.
- Without a path, it covers the **entire repo**, no matter which folder I am in.
- `git add -A` and `git add --all` are the same command.

### Paths and the Default Behaviour

- In Git 2.x, `git add <path>` already behaves like `git add -A <path>`.
- In **Git 1.x**, `git add <path>` ignored deleted files.
- To get the old behaviour in Git 2.x, add `--no-all` or `--ignore-removal` together with a path.
  - They do nothing when used without a path.

### `-u` (`--update`)

- Stages **modified and deleted files that Git already tracks**.
- Does **not** stage new (untracked) files.
- Without a path, it covers the whole repo. With a path, it covers only that path.

### `git add .` vs `git add -A`

- At the **top level** of the repo, they do the same thing.
- Inside a **subfolder**, they differ:

```text
repo/
  a.py          (changed)
  sub/
    b.py        (changed)
```

  - From `sub/`: `git add .` stages only `sub/b.py`.
  - From `sub/`: `git add -A` stages both `sub/b.py` **and** `a.py`.
- `git add .` is the same as `git add -A .` (with the current folder as the path).

### Why `git add *` Is Not Recommended

- `*` is a **shell wildcard**, not a Git feature. Bash replaces it with a list of file names **before** Git runs.
- So Git only receives whatever names the shell listed. Problems:
  - **Deleted files are not listed**, because they no longer exist in the folder, so they are usually not staged.
  - **Hidden files** (names starting with `.`, such as `.gitignore`) are **not** matched.
  - If a folder name is in the list, deleted files inside that folder **are** staged. This probably explains why one deleted file was staged and another was not in the video.
  - Names covered by `.gitignore` cause an "ignored" message.
- The result is unpredictable, so avoid `git add *` and `git add -A *`.
- If a pattern is needed, **quote it** so Git expands it, not the shell:
  - `git add "*.py"`

### Which One to Use

- Stage everything: `git add -A`
- Stage everything in the current folder: `git add .`
- Stage only changes to files Git already tracks: `git add -u`
- Stage specific files: `git add "file name.py"`
- Always run `git status` afterwards to check.

### Practice

1. In a test repo, commit two files, `a.txt` and `b.txt`.
2. Change `a.txt`, delete `b.txt`, and create `c.txt`.
3. Run one form at a time, then `git status`, then `git reset`:
   - `git add -A` → `c.txt` new, `a.txt` modified, `b.txt` deleted
   - `git add -u` → `a.txt` and `b.txt` staged, `c.txt` **not**
   - `git add --no-all .` → `a.txt` and `c.txt` staged, `b.txt` **not**
   - `git add *` → compare the result

### Quick Reference

| Command | Purpose |
|---|---|
| `git add -A` | Stage all changes in the repo |
| `git add .` | Stage all changes in this folder and below |
| `git add -u` | Stage changes to tracked files only |
| `git add --no-all <path>` | Stage new and modified files, not deletions |
| `git add "*.py"` | Quoted pattern, expanded by Git |
| `git reset` | Unstage everything |
| `git status` | Check what is staged |

---
*Previous: Part 10. Next: Part 12 (GitHub Pages).*
