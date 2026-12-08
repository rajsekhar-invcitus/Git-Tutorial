# GIT (Part 13): Undoing Mistakes and Recovering Commits

> Moved here from Part 4. Commands marked **rewrites history** change commit hashes, so use them only on commits that are **not pushed**. `git restore` (Part 4), `git cherry-pick` (Part 7) and `git stash` (Part 8) also help with mistakes.

### Forgot a File? Add It to the Last Commit

- Stage the file, then amend:
  - `git add <file>`
  - `git commit --amend --no-edit` → keeps the same message
  - Without `--no-edit`, an editor opens: edit the message, then save and close.
- Check with `git log --stat`, which lists the files changed in each commit. (The flag is `--stat`, not `--status`.)
- The commit hash changes, so this **rewrites history**: do it only before pushing.

### Removing a File from Git After Committing It

- `.gitignore` only affects files Git is **not tracking**. A file already committed stays tracked until you untrack it.
- `git reset` does **not** undo a commit. It only unstages files, so it is not the tool for this.
- Untrack a file or folder but **keep it on disk**:
  - `git rm --cached <file>`
  - `git rm --cached -r <folder>` (the `-r` is for folders)
- Never use plain `git rm` unless you also want the file **deleted from disk**.

#### Steps to Untrack a Committed Folder (e.g. `.vscode`)

1. Add the rule to `.gitignore` (the `\n` first avoids gluing it onto the last line):
   - `printf '\n.vscode/\n' >> .gitignore`
2. Untrack the folder, keeping it on disk:
   - `git rm --cached -r .vscode`
3. Stage the updated `.gitignore`:
   - `git add .gitignore`
4. Save the change in one of two ways:
   - **Normal way:** `git commit -m "Stop tracking .vscode"` (adds a new commit; the old commit still contains the file)
   - **Clean way, only if nothing is pushed yet:** `git commit --amend -m "Initial Commit: Python Notes"` (rewrites the last commit, so the file never appears in history)
5. Verify:
   - `git ls-files` → `.vscode/settings.json` should no longer be listed
   - `git status` → should say `working tree clean`

#### Important Notes

- `git commit --amend` **replaces** the last commit with a new one (new hash). It is safe only while the commit is **not pushed**.
- Once a commit is on GitHub and others may have it, do not rewrite it. Make a new commit instead.
- Files removed with `--cached` stay in your folder and are simply no longer tracked.

### Undoing a Commit with `git reset`

- `git reset` has three main modes. They differ in what happens to your **files** and **staging**:

| Command | Undoes the commit | Staging area | Your files on disk |
|---|---|---|---|
| `git reset --soft HEAD~1` | Yes | Kept (still staged) | Kept |
| `git reset --mixed HEAD~1` (default) | Yes | Cleared (unstaged) | Kept |
| `git reset --hard HEAD~1` | Yes | Cleared | **Changes discarded** |

- `HEAD~1` means "the commit before the latest one".
- `--hard` can permanently lose uncommitted work, so avoid it unless you are sure.

#### Undoing the Very First Commit (Root Commit)

- `git reset HEAD~1` fails on the first commit, because there is no earlier commit to go back to.
  - Error: `ambiguous argument 'HEAD~1'`
- Instead, delete the branch's pointer to the commit, then unstage:
  1. `git update-ref -d HEAD` → cancels the commit (the branch has no commits again)
  2. `git reset` → unstages all files
  3. `git status` → shows `No commits yet` and all files as untracked
- Your files stay on disk. Only the commit and staging are cancelled.
- `git log` afterwards says: `fatal: your current branch 'main' does not have any commits yet`

#### Do Not Use `rm -rf .git` for This

- It deletes the whole repo, including local settings such as a repo-specific email.
- Use it only when you truly want to start over from `git init`.

### Reset to Any Commit, Not Just `HEAD~1`

- `git reset --soft|--mixed|--hard <hash>` works like the table above, but moves back to any commit. `HEAD~1` is only a shortcut for "one commit back".
- `--hard` does **not** touch untracked files. They stay in the folder.
- Get the hash from `git log --oneline` (7 to 9 characters is enough).

### Removing Untracked Files: `git clean`

- After `git reset --hard`, files that were **never tracked** are still in the folder. Remove them with `git clean`:
  - `git clean -n` → dry run: only **shows** what would be deleted (always do this first)
  - `git clean -df` → delete them
- `-f` = force (Git refuses without it). `-d` = also delete untracked **folders**.
- Deleted files cannot be recovered with Git, because Git never tracked them.
- Files matched by `.gitignore` are kept. Add `-x` to remove those too.
- `git reset --hard <hash>` followed by `git clean -df` brings the folder back to exactly that commit. The `.git` folder stays, so the repo still exists.

### Safe Undo: `git revert` (Does Not Rewrite History)

- Use it when the bad commit is already **pushed** and others may have pulled it.
- `git log --oneline` → find the hash, then `git revert <hash>`.
  - Git opens an editor with `Revert "<old message>"`. Save and close, or skip it with `--no-edit`.
- It creates a **new commit** that does the opposite of the bad one. The log shows the mistake **and** its undo, and nobody's history breaks.
- Teammates who pull simply get one extra commit.
- The simplest history-safe fix of all: correct the code and make a new normal commit.

| | `reset` / `--amend` | `revert` |
|---|---|---|
| History | Rewritten | Kept, new commit added |
| Safe after push? | **No** | **Yes** |
| Bad commit in the log? | Disappears | Stays, followed by its undo |

### Recovering Lost Commits: `git reflog`

- `git reflog` is a diary of where `HEAD` has been: every commit, checkout, reset, amend and merge.
- Example:

```text
1a2b3c4 HEAD@{0}: reset: moving to 1a2b3c4
9f8e7d6 HEAD@{1}: commit: Complete subtract function
1a2b3c4 HEAD@{2}: commit (initial): Initial commit
```

- `9f8e7d6` is the commit lost by the reset. To get it back:
  1. `git checkout 9f8e7d6` → you are now in **detached HEAD** (on a commit, not on a branch).
  2. `git branch backup` → saves it on a branch so it cannot be lost again.
  3. `git checkout main` → back to normal. `backup` now holds the recovered commit.
- Or simply move the current branch back to it: `git reset --hard 9f8e7d6`.
- The reflog is **local only**. Entries last roughly 90 days (30 for unreachable commits), then garbage collection can erase them. Recover quickly.
- The command is one word: `reflog`.

### If You Already Pushed a Rewritten Commit

- A normal `git push` is **rejected**, because the histories no longer match.
- `git push --force-with-lease` overwrites the remote. Do **not** use it on shared branches unless the team agrees.
- Better: undo with `git revert` and push normally.

### Which Undo Tool Should I Use?

| Problem | Tool | Rewrites history? |
|---|---|---|
| Unwanted edits in a file | `git restore <file>` | No |
| Staged by mistake | `git restore --staged <file>` or `git reset <file>` | No |
| Wrong message or forgot a file in the last commit | `git commit --amend` | Yes |
| Commit on the wrong branch | `git cherry-pick` (Part 7), then `git reset` | Yes (on the old branch) |
| Remove commits locally | `git reset --soft/--mixed/--hard` | Yes |
| Delete untracked files | `git clean -df` | No |
| Undo a commit that is already shared | **`git revert <hash>`** | **No** |
| Recover "lost" commits | `git reflog`, then `git branch backup` | No |

- **Not pushed yet:** rewriting (`amend`, `reset`) is fine.
- **Already pushed or shared:** use `git revert`.

### Quick Reference

| Command | Purpose |
|---|---|
| `git commit --amend --no-edit` | Add staged changes to the last commit (unpushed only) |
| `git commit --amend -m "msg"` | Replace the last commit's message (unpushed only) |
| `git rm --cached <file>` / `-r <folder>` | Untrack a file / folder, keep it on disk |
| `git ls-files` | List all files Git is tracking |
| `git reset --soft HEAD~1` | Undo last commit, keep changes staged |
| `git reset --mixed HEAD~1` | Undo last commit, unstage, keep files |
| `git reset --hard HEAD~1` | Undo last commit and discard file changes |
| `git update-ref -d HEAD` | Cancel the first (root) commit |
| `git clean -n` / `git clean -df` | Preview / delete untracked files and folders |
| `git revert <hash>` | Undo a commit safely with a new commit |
| `git reflog` | Show where `HEAD` has been |

---
*Previous: Part 12. Next: Part 14 (history and tags).*
