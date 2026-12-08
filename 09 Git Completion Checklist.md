# GIT (Part 9): Completion Checklist

"Complete" here means a **solid working level**: enough Git to manage my own projects and contribute to other people's. Advanced topics come later.

### Notes Written (Parts 1 to 15)

- [x] Version control; centralized vs distributed; command structure; shell vs Git commands (Part 1)
- [x] `git config`: name, email, global vs local, changing and removing (Part 2)
- [x] `git init`, `git status`, three areas, `.gitignore` (Part 3)
- [x] `git add`, `git commit`, `git log`, `git diff`, `git restore` (Part 4)
- [x] `git clone`, `git remote -v`, `git branch -a` (Part 5)
- [x] Connecting to GitHub, `push`, `pull`, `fetch`, the 403 error, changing a username (Part 6)
- [x] Branches: create, switch, merge, conflicts, `cherry-pick`, delete (Part 7)
- [x] `git stash` (Part 8)
- [x] Visual diff and merge tools (Part 10)
- [x] The forms of `git add` (Part 11)
- [x] GitHub Pages, force push, github.dev (Part 12)
- [x] Undo and recovery: `amend`, `reset`, `clean`, `revert`, `reflog` (Part 13)
- [x] `git log` options, `git show`, `git blame`, tags (Part 14)
- [x] Forks and pull requests (Part 15)

### Practice Still To Do (about 2.5 hours in total)

Reading is not enough. Practise each one on a **test repo**, not on my notes repo.

- [ ] **Merge conflicts** (30 min, Part 7)
  - Change the same line on two branches, merge, then resolve the `<<<<<<<` markers by hand. Try `git merge --abort` once.
- [ ] **Safe undo** (30 min, Part 13)
  - Try `git restore`, `git commit --amend`, `git reset` (all three modes), `git revert`, and rescue a commit with `git reflog`.
- [ ] **`git fetch` vs `git pull`** (10 min, Part 6)
  - `fetch` downloads only. `pull` = `fetch` + merge.
- [ ] **Looking at history and tags** (25 min, Part 14)
  - `git log --oneline --graph --all`, `git show <id>`, `git blame <file>`, then `git tag -a v1.0` and `git push origin v1.0`.
- [ ] **Forks and pull requests** (30 min, Part 15)
  - Fork a repo, clone my fork, make a branch, push, open a pull request, sync with `upstream`.
- [ ] **Review and revise my notes** (30 min)
  - Read Parts 1 to 15 once and fix anything unclear.

### Later (not needed today)

- Rebase
- GitHub Issues, Projects and GitHub Actions
- SSH keys instead of HTTPS login

### Pace and Breaks

- Work for 50 minutes, then take a 10-minute break away from the screen.
- Eat and drink water between blocks.
- Stop when a topic stops making sense, and come back to it fresh.

### After Git

1. Next Python part
2. OOP
3. Pandas

---
*Previous: Part 8 (stash). Next: Part 10 (diff and merge tools).*
