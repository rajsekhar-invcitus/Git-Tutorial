# GIT (Part 7): Branching

### What a Branch Is

- A branch is a **movable label that points to a commit**. Creating one copies no files.

```text
main:        A --- B --- C ------------- M   (merge)
                          \             /
calc-divide:               D --- E ----
```

- `main` is the default branch. Other branches let me try a feature or an experiment without touching `main`.
- The Git Bash prompt shows the current branch, e.g. `(main)`.
- Commits are made on whichever branch I am on.

### Creating, Switching and Listing Branches

- Create a branch (does **not** switch to it):
  - `git branch <name>`
- Switch to a branch:
  - `git checkout <name>`
- Create **and** switch in one step:
  - `git checkout -b <name>`
- Newer equivalents:
  - `git switch <name>` → switch
  - `git switch -c <name>` → create and switch
- List branches:
  - `git branch` → local branches, with `*` marking the current one
  - `git branch -a` → local and remote branches
  - `git branch -v` → local branches with their latest commit
- Rename the **current** branch (e.g. to fix a typo):
  - `git branch -m <new-name>`
  - If the old name was already pushed, GitHub still has the old name until it is deleted there (see Deleting Branches).

#### Branch Names

- No spaces. Use hyphens: `14-os-module`.
- A **file name is not a branch name**:
  - `git push -u origin "14 OS Module"` → `fatal: invalid refspec '14 OS Module'`
  - Use the branch name: `git push -u origin 14-os-module`

### Working on a Branch

1. `git checkout -b <name>`
2. Edit and save files.
3. `git add <file>` or `git add -A`
4. `git commit -m "message"`
- The commit belongs to **that branch**.
- Switching back to `main` makes those changes disappear from the folder, because `main` does not have the commit yet. They come back after a merge or when switching back.
- If there are uncommitted changes that would be overwritten, Git refuses to switch and says so.

#### Messages That Look Like Errors

| What I saw | Meaning |
|---|---|
| `nothing to commit, working tree clean` | No file has changed since the last commit. A new branch has no changes by itself. |
| `fatal: pathspec 'substract' did not match any files` (from `git add substract`) | `git add` needs a **file** name. `substract` was a branch, not a file. |
| `Already up to date.` (after `git merge`) | The branch has no commits that `main` lacks, so there is nothing to merge. |

### Pushing a Branch to GitHub

- First push of a branch:
  - `git push -u origin <name>`
- After that, plain `git push` works on that branch.
- Example output:

```text
remote: Create a pull request for '14-os-module' on GitHub by visiting:
remote:      https://github.com/<user>/<repo>/pull/new/14-os-module
To https://github.com/<user>/<repo>.git
 * [new branch]      14-os-module -> 14-os-module
branch '14-os-module' set up to track 'origin/14-os-module'.
```

- `* [new branch]` → the branch now exists on GitHub.
- The link is for opening a **pull request**. A pull request only makes sense once the branch has commits that `main` lacks.
- `git branch -a` then also lists `remotes/origin/<name>`.
- A branch with no new commits can still be pushed. It appears on GitHub pointing at the same commit as `main`.

### Merging a Branch into `main`

1. Switch to the branch that should **receive** the changes:
   - `git checkout main`
2. Merge:
   - `git merge <branch-name>`
3. Upload the result:
   - `git push origin main`
- **Fast-forward:** if `main` has not moved since the branch was created, Git simply moves `main` forward to the branch's latest commit.
- `git branch --merged` lists the branches already merged into the current one. A branch with no extra commits also appears there.
- See where every branch points:
  - `git log --oneline --graph --all`
- Before merging, update `main` first: `git checkout main`, then `git pull origin main`.
- If both branches changed the same lines, Git reports a **merge conflict** (see Merge Conflicts below).

### Merge Conflicts

- A conflict happens when two branches changed the **same lines**. Git cannot decide, so the merge stops and marks the file:

```text
<<<<<<< HEAD
my version (the branch I am on)
=======
their version (the branch being merged)
>>>>>>> calc-divide
```

1. Open the file and keep the correct code. Delete the three marker lines.
2. `git add <file>`
3. `git commit` (finishes the merge)
- To cancel the merge and go back to before it: `git merge --abort`.
- A visual merge tool can help: see Part 10 (`git mergetool`).

### Moving a Commit to Another Branch: `git cherry-pick`

- Scenario: a commit (e.g. "Complete subtract function") was made on `main`, but belongs on the existing branch `subtract-feature`.
1. `git log --oneline` → copy the first 6 to 7 characters of the commit's hash.
2. `git checkout subtract-feature`
3. `git cherry-pick <hash>`
- `cherry-pick` makes a **new commit** on the current branch with the same changes and message, but a **different hash**.
- The original commit **stays on `main`**. Cherry-pick **copies**, it does not move.
- To finish the "move", remove it from `main`: `git checkout main`, then `git reset --soft <hash-of-the-commit-before-it>` (see Part 13 for the reset modes). Only do this if `main` is not pushed.

### Deleting Branches

- Delete a **local** branch:
  - `git branch -d <name>`
  - Output: `Deleted branch 14-os-module (was 862b531).`
  - `-d` refuses to delete a branch with unmerged commits. `-D` forces it, so use it carefully.
  - A branch cannot be deleted while it is the current one. Switch to `main` first.
- Delete a branch on **GitHub**:
  - `git push origin --delete <name>`
  - Output: ` - [deleted]         <name>`
- Deleting the local branch does **not** delete the GitHub one.
  - `git branch -a` keeps showing `remotes/origin/<name>` until it is deleted on the remote.
  - `git fetch --prune` removes remote-branch entries that no longer exist on GitHub.

#### Mistakes When Deleting

| What I saw | Cause |
|---|---|
| `error: branch '14-os-modula' not found` | Typo in the branch name |
| `error: unknown option` (from `git push origin --14-os-module`) | The `--` was put in front of the **name**. The flag is `--delete`, and the name comes after it. |
| `error: the branch '<name>' is not fully merged` | The branch has commits that `main` does not have. Merge it first, or use `git branch -D <name>` to throw those commits away. |
| An error saying the branch is checked out (from `git branch -d <name>`) | I am still **on** that branch. Run `git checkout main` first. |

### Worked Example: Merge and Delete a Branch (`substract`)

1. Check for unsaved work: `git status`
   - If it lists changes to keep, commit them first: `git add -A` then `git commit -m "message"`.
2. Switch to the branch that should receive the changes: `git checkout main`
3. Merge: `git merge substract`
   - `Already up to date.` → the branch had no commits that `main` lacked. Nothing to merge.
   - A `Fast-forward` line with a list of changed files → the branch's commits are now in `main`.
4. Upload `main`, only if step 3 brought in changes: `git push origin main`
5. Delete the **local** branch: `git branch -d substract`
   - Output: `Deleted branch substract (was <id>).`
6. Check whether the branch is also on GitHub: `git branch -a`
   - `remotes/origin/substract` is listed → it was pushed. Delete it there too: `git push origin --delete substract`
   - Not listed → it only ever existed on this computer. Nothing more to do.
7. Confirm the final state: `git log --oneline --graph --all`

- A branch that was **never pushed** has no `remotes/origin/<name>` entry, so step 6's second command is not needed.
- Use `git branch -D substract` (capital `D`) only when the branch's commits should be **thrown away**.

### The Branch Workflow in Short

1. `git checkout -b feature-name`
2. Edit, `git add -A`, `git commit -m "message"`
3. `git push -u origin feature-name`
4. `git checkout main`
5. `git merge feature-name`
6. `git push origin main`
7. Clean up: `git branch -d feature-name` and `git push origin --delete feature-name`

### Quick Reference

| Command | Purpose |
|---|---|
| `git branch` | List local branches |
| `git branch -a` | List local and remote branches |
| `git branch <name>` | Create a branch |
| `git checkout <name>` | Switch to a branch |
| `git checkout -b <name>` | Create and switch |
| `git switch -c <name>` | Create and switch (newer) |
| `git branch -m <new-name>` | Rename the current branch |
| `git push -u origin <name>` | Push a branch and set up tracking |
| `git merge <name>` | Merge a branch into the current one |
| `git merge --abort` | Cancel a merge that stopped on a conflict |
| `git cherry-pick <hash>` | Copy a commit onto the current branch |
| `git branch --merged` | List branches already merged |
| `git log --oneline --graph --all` | Show where each branch points |
| `git branch -d <name>` | Delete a local branch (safe) |
| `git push origin --delete <name>` | Delete a branch on GitHub |
| `git fetch --prune` | Drop remote-branch entries that no longer exist |

---
*Previous: Part 6. Next: Part 8 (stash).*
