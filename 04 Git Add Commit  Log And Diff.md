# GIT (Part 4): Add, Commit, Log and Diff

### Staging Files: `git add`

- `git add` moves changes from the working directory into the **staging area**, ready for the next commit.
- Variants:
  - `git add <file>` → stage one file (quote names with spaces: `git add "01 Strings.py"`)
  - `git add .` → stage everything in the current folder and below
  - `git add -A` → stage **all** changes in the whole repo (new, modified and deleted files)
- Files matched by `.gitignore` are **never staged** (e.g. `__pycache__/`).
- After staging, `git status` shows a new section:
  - `Changes to be committed:` → files that are staged
  - `new file:` → the file is new to Git
  - `modified:` → a tracked file was changed
  - `deleted:` → a tracked file was removed

### Unstaging Files

- Staging is reversible, and your files are **not** changed or deleted.
- Unstage everything:
  - `git reset`
- Unstage one file:
  - `git reset <file>`
- Once you have at least one commit, you can also use:
  - `git restore --staged <file>`
- In a repo with **no commits yet**, Git's own hint is:
  - `git rm --cached <file>`
- After unstaging, files go back to `Untracked files:` in `git status`.
- `git reset` with no options prints nothing when it works. Check with `git status`.
- **Warning:** `git reset --hard` is different. It **discards changes in your files**. Avoid it for now.

### Discarding Unstaged Edits: `git restore`

- Edited a file and want the changes gone? Check first with `git diff`, then:
  - `git restore <file>` (Git 2.23 and later)
  - `git checkout -- <file>` (older way)
- The file goes back to its last committed version, and `git status` says `working tree clean`.
- History is not touched, but the discarded edits are **gone for good**, because they were never committed.

### Seeing What Changed: `git diff`

- `git diff` shows changes in the working folder that are **not staged yet**.
- `git diff --staged` shows changes that are **staged** (compared with the last commit).
- After `git add`, plain `git diff` prints **nothing**, because the changes have moved to the staging area.
- It works on **tracked** files only. A brand-new untracked file does not appear.
- If the output is long, use `Space` to scroll and `q` to quit.

#### Reading the Output

- Example:

```diff
diff --git a/.gitignore b/.gitignore
index 8a294a2..8a7a709 100644
--- a/.gitignore
+++ b/.gitignore
@@ -1,3 +1,4 @@
 .vscode
 .pyc
-__pycache__
\ No newline at end of file
+__pycache__
+.pdf
\ No newline at end of file
```

- `diff --git a/.gitignore b/.gitignore` → the file being compared (`a` = old version, `b` = new version).
- `index 8a294a2..8a7a709` → the old and new content IDs.
- `--- a/...` and `+++ b/...` → old file and new file.
- `@@ -1,3 +1,4 @@` → the old version had 3 lines starting at line 1, and the new one has 4.
- Line markers:
  - `-` → line **removed**
  - `+` → line **added**
  - no marker → unchanged line, shown for context
- `\ No newline at end of file` → the last line has no line break at its end. It is harmless.
  - This is why `__pycache__` shows as removed **and** added: adding a line after it gave it a line break, so Git sees that line as changed.

### Comparing Two Commits or Branches

- `git diff <hash1> <hash2>` → what changed between two commits (`-` only in the first, `+` only in the second). Get hashes from `git log --oneline`.
- `git diff main <branch>` → compare two branches.
- `git diff HEAD` → working directory vs the last commit.
- `git diff --stat <hash1> <hash2>` → only a summary of the files changed.
- For a visual comparison, see Part 10.

### Saving a Snapshot: `git commit`

- `git commit -m "message"` saves everything that is staged as one commit.
- Only **staged** files go into the commit.
- Write a short, clear message, e.g. `Initial Commit: Python Notes`.
- Example output:

```text
[main (root-commit) 56282bd] Initial Commit: Python Notes
 20 files changed, 1005 insertions(+)
 create mode 100644 .gitignore
```

- How to read it:
  - `main` → the branch the commit was made on.
  - `root-commit` → the very first commit of the repo.
  - `56282bd` → the short ID (hash) of the commit.
  - `20 files changed, 1005 insertions(+)` → size of the snapshot.
  - `create mode 100644` → a normal, non-executable file.
- After committing, `git status` says `nothing to commit, working tree clean`.

### Second and Later Commits

- Example:

```text
$ git commit -m "Ignore Pdf and pyc files"
[main 862b531] Ignore Pdf and pyc files
 1 file changed, 3 insertions(+), 2 deletions(-)
```

- `root-commit` appears **only on the first commit**. Later commits show just `[branch id]`.
- `3 insertions(+), 2 deletions(-)` → a **changed** line counts as one deletion plus one insertion.
- Right after committing:
  - `git diff` prints **nothing**, because there are no unstaged changes.
  - `git log` lists commits **newest first**. Each one has its own ID, and `HEAD -> main` marks the latest.
- If an earlier commit's ID changed (e.g. after `git commit --amend`), that is expected: amending creates a new commit and a new ID.

### Error: `command not found` When Committing (Invisible Character)

- Example:

```text
$ git commit -m "my message"
bash: $'\302\224git': command not found
```

- Meaning: there is an **invisible character** in front of `git`, so Bash looks for a command called `<invisible>git`, which does not exist.
  - `\302\224` are the bytes of an invisible control character.
- Usual cause: **copying and pasting** a command from a chat, document or web page.
- Nothing was committed, and staged files stay staged. Check with `git status`.
- Fix:
  - **Type the command by hand**, or paste it and delete the first character before running it.
  - Use plain straight quotes `"` around the message, not curly quotes.
- Confirm the commit worked with `git log --oneline`.

### Viewing History: `git log`

- `git log` lists commits, newest first. Each entry shows:
  - **commit** → the full 40-character ID (hash)
  - **(HEAD -> main)** → `HEAD` is where you are now, and it points to the `main` branch
  - **Author** → the name and email taken from `git config`
  - **Date** → when the commit was made
  - The commit **message**
- The Author line is the way to **confirm which name and email** your commits use.
- Handy variants:
  - `git log --oneline` → one line per commit
  - `git show` → the details and changes of the latest commit
- If the log is long, press `q` to quit.

### Where Is a Commit Stored?

- **On your own computer**, inside the hidden `.git` folder of the project.
- Commits are saved as compressed objects in `.git/objects/`.
  - The folder name is the first 2 characters of the hash, and the file name is the rest.
  - Example: commit `56282bd...` lives in `.git/objects/56/`.
- Look inside:
  - `ls .git/objects`
  - `git cat-file -p 56282bd` → prints the commit's contents (use your own hash)
- **A commit is not on GitHub until you push it.**
  - Committing is **local only** and works offline.
  - GitHub only shows what you `git push`.
- Check whether the repo is connected to a remote:
  - `git remote -v`
  - Empty output = no remote yet, so nothing can be pushed.

### The Basic Workflow So Far

1. Edit files in the working folder.
2. `git add` → stage the changes.
3. `git commit -m "message"` → save a snapshot locally.
4. `git push` → upload commits to GitHub (see Part 6).

### Quick Reference

| Command | Purpose |
|---|---|
| `git add <file>` | Stage one file (quote names with spaces) |
| `git add .` | Stage everything in this folder |
| `git add -A` | Stage all changes in the repo |
| `git reset` / `git reset <file>` | Unstage everything / one file (files stay safe) |
| `git restore --staged <file>` | Unstage one file (after the first commit) |
| `git restore <file>` | Discard unstaged edits |
| `git <command> -h` | Short help in the terminal |
| `git diff` / `git diff --staged` | Show unstaged / staged changes |
| `git diff <h1> <h2>` | Compare two commits |
| `git commit -m "msg"` | Save staged changes as a commit |
| `git log` / `git log --oneline` | Show commit history (full / short) |
| `git remote -v` | Show connected remotes (empty if none) |

---
*Previous: Part 3 (init, status, .gitignore). Undoing commits, `revert`, `reflog` and `reset` continue in Part 13.*
