# GIT (Part 14): Looking at History, `git show`, `git blame` and Tags

> New note (not from Corey's videos). Practise on a **test repo**.

### `git log` Options

| Command | What it shows |
|---|---|
| `git log` | Full history, newest first (`q` to quit) |
| `git log --oneline` | One line per commit (short hash + message) |
| `git log --oneline --graph --all` | A text **graph** of every branch and merge |
| `git log -3` | Only the last 3 commits |
| `git log --stat` | Which files each commit changed |
| `git log -p` | The full changes (diff) of each commit |
| `git log --author="Name"` | Only commits by that author |
| `git log --since="2 weeks ago"` | Commits from the last two weeks |
| `git log --oneline <file>` | Only commits that touched that file |
| `git log main..feature` | Commits on `feature` that are not on `main` |

- Combine them: `git log --oneline --graph --all -10`.
- `HEAD -> main` in the output marks where I am now.

### `git show`: One Commit in Detail

- `git show` → the latest commit: message, author, date and the changes.
- `git show <hash>` → any commit. 7 characters of the hash is enough.
- `git show HEAD~1` → the commit before the latest one (`HEAD~2` goes further back).
- `git show <hash> --stat` → only the list of files changed.
- `git show <hash>:<file>` → the **file as it was** in that commit.
- It also works on tags and branches: `git show v1.0`.

### `git blame`: Who Changed Each Line

- `git blame <file>` → every line with the **commit hash, author and date** of its last change.
- `git blame -L 10,20 <file>` → only lines 10 to 20.
- Use it to find **when** and **why** a line changed: copy the hash, then run `git show <hash>`.
- It is for understanding history, not for blaming people. It is also useful on my own old code.

### Tags: Naming a Specific Commit

- A **tag** is a permanent label on a commit, usually used for **releases** (`v1.0`, `v2.1.3`). Unlike a branch, it never moves.

| Type | Command | Notes |
|---|---|---|
| Lightweight | `git tag v1.0` | Just a label |
| Annotated | `git tag -a v1.0 -m "First release"` | Stores author, date and message. **Preferred for releases.** |
| On an older commit | `git tag -a v0.9 <hash> -m "Beta"` | Tag a commit that is not the latest |

- List tags: `git tag`
- Inspect one: `git show v1.0`
- **Tags are not pushed automatically.** Push them:
  - `git push origin v1.0` → one tag
  - `git push origin --tags` → all tags
- Delete a tag:
  - Locally: `git tag -d v1.0`
  - On GitHub: `git push origin --delete v1.0`
- Look at the code at a tag: `git checkout v1.0` → **detached HEAD** (read-only look). Go back with `git checkout main`. To work from it: `git checkout -b fix-v1 v1.0`.
- On GitHub, a pushed tag can be turned into a **Release** (Releases section of the repo).

### Practice

1. In a test repo, make 4 commits on `main` and one branch with 2 commits.
2. Run `git log --oneline --graph --all`, then `git log -p -2`.
3. Pick a hash and run `git show <hash>` and `git show <hash>:<file>`.
4. Run `git blame <file>` and follow one line back to its commit.
5. Tag the latest commit `v1.0` (annotated), push the tag, delete it locally and on GitHub.

### Quick Reference

| Command | Purpose |
|---|---|
| `git log --oneline --graph --all` | Graph of all branches |
| `git show <hash>` | One commit in detail |
| `git show <hash>:<file>` | A file as it was in that commit |
| `git blame <file>` | Who last changed each line |
| `git tag -a v1.0 -m "msg"` | Create an annotated tag |
| `git tag` | List tags |
| `git push origin v1.0` / `--tags` | Push one tag / all tags |
| `git tag -d v1.0` | Delete a tag locally |
| `git push origin --delete v1.0` | Delete a tag on GitHub |

---
*Previous: Part 13 (undo and recovery). Next: Part 15 (forks and pull requests).*
