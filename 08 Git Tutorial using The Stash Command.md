# Git Tutorial: Using the Stash Command

Notes from Corey Schafer's Git tutorial on YouTube.

### What Stash Is For

- `git stash` saves **uncommitted changes** to a safe place and restores the folder to the last commit.
- Use it when I have changes I do not want to commit yet, for example:
  - I need to switch branches without committing half-done work.
  - I made changes on the wrong branch and want them on another one.
- Nothing in the commit history changes.
- The stash lives **inside my local repo** (`.git`). It stays until I drop it, and `git push` does **not** upload it.

### Commands

| Command | What it does |
|---|---|
| `git stash push -m "message"` | Stash the changes, with a title that says what they are |
| `git stash save "message"` | Older form of the same command (still works) |
| `git stash` | Stash with a default title |
| `git stash push -u -m "message"` | Also stash **untracked** (new) files |
| `git stash push -m "message" <file>` | Stash only one file or path (Git 2.13+) |
| `git stash branch <name>` | Create a branch from the newest stash, apply it, and drop it |
| `git stash list` | Show all stashes |
| `git stash show` | Summary of the newest stash |
| `git stash show -p stash@{0}` | Full changes inside a stash |
| `git stash apply` | Re-apply the newest stash. It **stays** in the list. |
| `git stash apply stash@{1}` | Re-apply a specific stash |
| `git stash pop` | Re-apply the newest stash **and drop it** from the list |
| `git stash drop stash@{1}` | Delete one stash without applying it |
| `git stash clear` | Delete **all** stashes |

### Reading `git stash list`

```text
stash@{0}: On main: Add function
stash@{1}: On main: Fix typo
```

- Format: `stash@{index}: On <branch>: <title>`
- The **newest** stash is always `stash@{0}`. When a new one is added, older ones move up by one (0 → 1, 1 → 2, and so on).
- `apply` and `pop` with no index use the top one, `stash@{0}`.
- If there are several stashes, run `git stash pop` once per stash to bring them back one at a time.

### Apply vs Pop

- `apply` → changes come back **and the stash is kept**. Check with `git stash list`.
- `pop` → changes come back **and the stash is deleted**.
- If applying causes a merge conflict, `pop` keeps the stash so nothing is lost.
- A dropped stash is very hard to get back, so check `git stash list` before `drop` or `clear`.

### Why `git status` and `git diff` Show Nothing

- After stashing, the changes are **no longer in the working folder**, so `git status` says `working tree clean` and `git diff` prints nothing.
- This is expected, not a bug or a security hole.
- To see what is stashed, use `git stash list`, `git stash show` or `git stash show -p`.

### Example: Move Changes from One Branch to Another

Changes were made on `main` (called `master` in the video), but they belong on another branch (`add`).

1. `git stash push -m "Add function"` → changes saved, `main` is clean
2. `git checkout add` → switch to the target branch
3. `git stash pop` → changes come back on `add` (repeat for more stashes)
4. `git add .` → stage them
5. `git commit -m "Add function"` → commit on `add`
6. `git status` and `git log` → check the result

### Important Notes

- By default stash saves only **tracked** files. New files need `-u`.
- Stash is local: it is not on GitHub and not shared with anyone else.
- Always give a stash a title with `-m`, so `git stash list` stays readable.

---
*Previous: Part 7 (branching). Next: Part 9 (checklist).*
