# GIT (Part 15): Forks and Pull Requests

> New note (not from Corey's videos). GitHub's buttons and menus can change slightly, but the steps stay the same. Practise on a **practice repo** of your own first.

### Why Forks Exist

- Cloning someone else's repo does **not** let me push to it (Part 5). I can only push to repos I own or have write access to.
- A **fork** is my **own copy of that repo on GitHub**. I can push to it freely.
- A **pull request (PR)** asks the original owner to **pull my changes** into their repo. They review it, comment, and merge it or not.

| Word | Meaning |
|---|---|
| **Original repo** | The project I want to contribute to. Called `upstream`. |
| **Fork** | My copy of it on GitHub. Called `origin` after I clone it. |
| **Clone** | The copy on my computer, made from my fork. |
| **Pull request** | A request to merge my branch into the original repo |

### The Full Flow

```text
Original repo (upstream) --fork--> My fork (origin) --clone--> My computer
My computer --push branch--> My fork --pull request--> Original repo
```

1. On GitHub, open the original repo and click **Fork** (top right). Create the fork under my account.
2. Clone **my fork** (not the original): `git clone https://github.com/<my-username>/<repo>.git` then `cd <repo>`
3. Add the original as a second remote called `upstream`:
   - `git remote add upstream https://github.com/<owner>/<repo>.git`
   - `git remote -v` → shows `origin` (my fork) and `upstream` (the original).
4. Make a **new branch** for the change (never work on `main`): `git checkout -b fix-typo`
5. Edit, then `git add` and `git commit -m "Fix typo in README"`.
6. Push the branch to **my fork**: `git push -u origin fix-typo`
7. On GitHub, open my fork. A **Compare & pull request** button appears. Click it.
8. Check the two sides: **base repository** = the original repo and its `main`, **head repository** = my fork and `fix-typo`.
9. Write a clear **title** and a short **description** (what and why), then click **Create pull request**.
10. The owner may comment or ask for changes. To update the PR, **commit and push more to the same branch**. The PR updates by itself.
11. When it is merged, clean up: delete the branch on GitHub, then locally with `git branch -d fix-typo`.

### Keeping My Fork Up to Date

- The original keeps changing, but my fork does not update by itself. To catch up:
  1. `git checkout main`
  2. `git fetch upstream`
  3. `git merge upstream/main` (or `git pull upstream main`)
  4. `git push origin main`
- Do this **before** starting each new branch, so the work starts from the latest code.

### Good Pull Request Habits

- **One change per PR**, kept small and focused.
- Read the project's **CONTRIBUTING.md** and README first. Many projects have rules for style and tests.
- Write a clear title (`Fix typo in README`, not `changes`) and say **what** changed and **why**.
- Be polite and patient with reviewers. Reply to comments and push the fixes.
- For big changes, open an **Issue** first to ask whether the owner wants it.

### Pull Requests Inside One Repo (Teams)

- At work there is usually **no fork**: everyone has write access to the same repo.
- The flow is the same, minus the fork: branch → commit → `git push -u origin <branch>` → open a PR from that branch into `main` → review → merge.
- This is the **reason to push a branch** (Part 7): the PR is how teammates review it.

### Common Problems

| Problem | Cause / fix |
|---|---|
| `403` on push | Pushing to the original instead of my fork. Check `git remote -v`: `origin` must be my fork. |
| No **Compare & pull request** button | The branch was not pushed yet, or I pushed to the wrong remote. |
| PR shows many unrelated commits | The branch was made from an outdated `main`. Sync the fork first, then rebase or recreate the branch. |
| Merge conflict in the PR | The original changed the same lines. Merge `upstream/main` into my branch, fix the conflict (Part 7), push again. |

### Practice

1. Fork a repo made for practice (for example, create a second GitHub account or use a friend's practice repo).
2. Clone the fork, add `upstream`, make a branch, change one line, push.
3. Open a PR, merge it, then sync the fork with `upstream`.

### Quick Reference

| Command | Purpose |
|---|---|
| `git remote add upstream <url>` | Add the original repo as `upstream` |
| `git remote -v` | Check `origin` (my fork) and `upstream` |
| `git checkout -b <branch>` | New branch for the change |
| `git push -u origin <branch>` | Push the branch to my fork |
| `git fetch upstream` | Download the original's new commits |
| `git merge upstream/main` | Bring them into my `main` |
| `git push origin main` | Update my fork's `main` |

---
*Previous: Part 14 (history and tags). End of the series.*
