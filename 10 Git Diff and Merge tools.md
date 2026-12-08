# GIT (Part 10): Visual Diff and Merge Tools

### Why Use One

- `git diff` shows changes as plain text in the terminal. It is hard to read when many lines changed.
- A **visual tool** shows the old and new versions side by side, with the changes highlighted.
- Git has two commands that open such a tool:
  - `git difftool` → compare versions of a file
  - `git mergetool` → resolve **merge conflicts** (when two branches changed the same lines)

### Commands vs Tools

| Command | Purpose |
|---|---|
| `git diff` | Show changes as text in the terminal |
| `git difftool` | Show the same changes in a visual tool |
| `git merge <branch>` | Merge a branch into the current one |
| `git mergetool` | After a merge conflict, open the visual tool to fix it |

- `git merge` does **not** show differences. It combines branches. Only `git mergetool` opens a visual merge tool, and only when there is a conflict.

### Setup with VS Code (Free, Already Installed)

1. Check that VS Code works from the terminal: `code --version`
2. Set it as the diff tool:
   - `git config --global diff.tool vscode`
   - `git config --global difftool.vscode.cmd 'code --wait --diff $LOCAL $REMOTE'`
3. Set it as the merge tool:
   - `git config --global merge.tool vscode`
   - `git config --global mergetool.vscode.cmd 'code --wait --merge $REMOTE $LOCAL $BASE $MERGED'`
4. Optional: skip the "Launch tool?" question each time:
   - `git config --global difftool.prompt false`
5. Check with `git config --global --list`.

### Using the Tools

- Compare unstaged changes: `git difftool`
- Compare staged changes: `git difftool --staged`
- Compare two branches: `git difftool main other-branch`
- After a merge stops with a conflict: `git mergetool`
  - Fix each file in the tool, save, and close it.
  - Then `git add <file>` and `git commit` to finish the merge.
- `git mergetool` may leave `.orig` backup files. Remove them, or run:
  - `git config --global mergetool.keepBackup false`

### Free Tools to Choose From

| Tool | Notes |
|---|---|
| **VS Code** | Already installed, easy to use, has a built-in merge editor. Best starting choice. |
| **Meld** | Free and open source, clear 3-way merge view |
| **KDiff3** | Free, widely used for merging |
| **P4Merge** | Free, good 3-way merge |
| **DiffMerge** | Free to download, but **no longer updated**. Works, but newer tools are better. |

- Setup for each tool is different. Use the commands from that tool's own documentation.

### Other Commands for Checking What Happened

- `git diff` → what changed in files
- `git log` and `git log --oneline --graph --all` → commit history
- `git branch -a` → branches
- `git reflog` → a record of where `HEAD` has been (every checkout, commit, merge and reset)
  - Useful for finding a commit that seems lost, e.g. after a bad reset.
  - The name is **one word**: `reflog`, not `ref log`.
  - How to recover a lost commit with it: Part 13.

### Quick Reference

| Command | Purpose |
|---|---|
| `git config --global diff.tool vscode` | Choose VS Code as the diff tool |
| `git config --global merge.tool vscode` | Choose VS Code as the merge tool |
| `git difftool` | Open changes in the visual tool |
| `git difftool --staged` | Same, for staged changes |
| `git mergetool` | Resolve conflicts in the visual tool |
| `git reflog` | Show where `HEAD` has been |

---
*Previous: Part 9 (checklist). Next: Part 11 (`git add` options).*
