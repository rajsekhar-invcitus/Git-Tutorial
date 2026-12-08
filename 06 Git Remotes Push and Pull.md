# GIT (Part 6): Remotes, Push and Pull

### `git pull` Errors When There Is No Remote

- A repo created with `git init` has **no remote** until one is added.
  - Check with `git remote -v`. Empty output means no remote.
- `git pull` = download new commits from the remote (`git fetch`) **and** merge them into my branch.
- Correct syntax:
  - `git pull <remote> <branch>`
  - Example: `git pull origin main`
  - The first word is the **remote's name** (usually `origin`), and the second is the **branch**.
- `origin` is just a nickname for a URL. It exists only after:
  - `git clone <url>` (set automatically), or
  - `git remote add origin <url>` (added by hand)

#### Errors and What They Mean

| Error | Meaning |
|---|---|
| `There is no tracking information for the current branch.` | My local branch is not linked to any branch on a remote |
| `fatal: 'origin' does not appear to be a git repository` | No remote named `origin` exists in this repo yet |
| `fatal: 'main' does not appear to be a git repository` | Wrong syntax: Git read `main` as the **remote's name** |
| `fatal: 'head' does not appear to be a git repository` | Same mistake: `head` is not a remote |
| `Could not read from remote repository.` | The remote is missing, or I have no access to it |

#### How to Fix It

1. Create an **empty** repo on GitHub (no README, `.gitignore` or license) and copy its URL.
2. Connect it: `git remote add origin <url>`
3. Verify: `git remote -v` should now show `origin` with a fetch and a push URL.
4. Upload my commits and set up tracking: `git push -u origin main`
5. From now on, plain `git push` and `git pull` work without extra words, because `-u` linked `main` to `origin/main`.

#### Important Notes

- Pulling only makes sense **after** a remote exists and has commits I do not have yet.
- A clean `git status` (`working tree clean`) with these errors is fine. The local repo is healthy; it just has no remote.
- Do not guess at words after `git pull`. The format is always `git pull <remote> <branch>`.

### Connecting a Local Repo to GitHub (First Push)

#### Step 1: Create an Empty Repo on GitHub

- On github.com, create a **New repository** and fill in:
  - **Repository name:** short, no spaces (GitHub turns spaces into hyphens)
  - **Description:** optional
  - **Visibility:** Public (anyone can see it) or Private (only me). It can be changed later.
- Leave these **off**: Add README, Add `.gitignore`, Add license.
  - The local repo already has its own files and history. If GitHub creates files too, the first push is rejected because the two histories do not match.
- Leave the hash algorithm on **SHA-1** (the standard).
- Click **Create repository**, then copy the HTTPS URL: `https://github.com/<user>/<repo>.git`

#### Step 2: Connect and Push

1. `git remote add origin <url>` (type the real URL, without `< >`)
2. `git remote -v` → `origin` appears twice, once for fetch and once for push
3. `git push -u origin main`
- `-u` is short for `--set-upstream`. It links local `main` to `origin/main`, so later a plain `git push` or `git pull` works.
- On the first push, a browser window may open for login (`info: please complete authentication in your browser...`). Log in with the GitHub account that owns the repo.

#### Reading the Output

```text
Writing objects: 100% (23/23), 13.31 KiB | 1.48 MiB/s, done.
To https://github.com/<user>/<repo>.git
 * [new branch]      main -> main
branch 'main' set up to track 'origin/main'.
```

- `Writing objects ... (23/23)` → Git uploaded 23 objects (commits, folder snapshots and file contents).
- `* [new branch] main -> main` → `main` now exists on GitHub.
- `branch 'main' set up to track 'origin/main'` → the effect of `-u`.
- Pushing again with nothing new prints `Everything up-to-date`.

#### Common Mistakes When Connecting

| What happened | Cause | Fix |
|---|---|---|
| `syntax error near unexpected token` | Typed the `< >` around the URL. They are placeholders, and Bash reads `<` as a redirect. | Type the URL only |
| `fatal: The current branch main has no upstream branch` | Ran `git push -u` with no remote or branch | `git push -u origin main` |
| `error: remote origin already exists.` | Ran `git remote add origin` a second time | Change it: `git remote set-url origin <url>`. Or `git remote remove origin`, then add again. |
| `Could not resolve host: <name>` | The URL is missing `github.com` | Use the full URL (next section) |
| `403` error | Pushing with the wrong GitHub account | See the 403 section below |

### Error: 403 Permission Denied (Wrong GitHub Account)

- Example:

```text
remote: Permission to <owner>/<repo>.git denied to <other-user>.
fatal: unable to access 'https://github.com/<owner>/<repo>.git/': The requested URL returned error: 403
```

- Meaning: Git logged in, but as a **different GitHub account** from the one that owns the repo. Windows had saved the other account's login, and Git reused it.
- This is about the **login used to push**. It has nothing to do with the commit email (`user.email`).

#### Fix 1: Put the Username in the Remote URL

- `git remote set-url origin https://USERNAME@github.com/USERNAME/REPO.git`
- Parts of the URL:
  - `https://` → protocol
  - `USERNAME@` → which account to log in with
  - `github.com` → the website
  - `/USERNAME/REPO.git` → the owner and the repo
- If `github.com` is left out, the error is `Could not resolve host: USERNAME`.
- Check with `git remote -v`, then run `git push -u origin main` and log in as `USERNAME`.
- If the browser is already signed in to the other account, sign out or switch accounts first.

#### Fix 2: Remove the Saved Login

1. Open **Credential Manager** from the Windows search.
2. Go to **Windows Credentials**.
3. Find `git:https://github.com` and click **Remove**.
4. Push again and log in with the correct account.
- This removes the saved GitHub login for every account that uses that entry, so Git asks again the next time.

### Verifying That a Push Worked

- **On GitHub:**
  - Open the repo page and refresh. The files should be there, with `README.md` shown under the file list.
  - Click the commits link. The top commit's ID should match the one in `git log`.
  - Files matched by `.gitignore` do not appear on GitHub.
- **In the terminal:**
  - `git status` → `Your branch is up to date with 'origin/main'`
    - Unpushed commits show as `Your branch is ahead of 'origin/main' by 1 commit`.
  - `git branch -vv` → shows `[origin/main]` next to `main`, meaning it is linked to GitHub.
  - `git ls-remote origin` → asks GitHub directly. The `refs/heads/main` line should have the same ID as `git rev-parse HEAD`.
  - `git push` → `Everything up-to-date` means nothing is left to send.
- Edited and committed but forgot to push? GitHub will not show the change until `git push` is run.

### Changing Your GitHub Username

- The username is changed on GitHub, in Settings under the Account section. Changing it in Git Bash is a separate step.
- What GitHub does and does not handle:
  - References to the repos are redirected automatically to the new name.
  - That redirect stops working if someone else later takes the old username and creates a repo with the same name.
  - The old username becomes available for anyone to claim.
  - The old profile link gives a 404.
  - Gist links change, and the old ones give a 404.
  - Commits that use GitHub-provided email addresses may be affected.

#### Steps in Git Bash After the Change

1. `git remote set-url origin https://NEWNAME@github.com/NEWNAME/REPO.git`
2. `git remote -v` → both lines show the new name and `github.com`
3. `git push` → `Everything up-to-date` means the connection works
4. Optional: `git config --global user.name "NEWNAME"` changes the label on **future** commits.
- If the push says access is denied, remove the old `git:https://github.com` entry in Credential Manager and log in again.
- Update the profile link everywhere it was shared (resume, LinkedIn).

#### What Happens to Existing Commits

- GitHub links a commit to an account by its **email**. Commits made with an email that is on the account show under the new username automatically.
- Check on GitHub (Settings → Emails) that the commit email is listed and verified.
- The name text in the `Author:` line of `git log` stays as it was. Changing it means rewriting history, which is not needed.

### Pull Before You Push (`git fetch` vs `git pull`)

- Other people push to the same remote, so it may have **commits I do not have**.
- Pull first, then push: `git pull origin main`, then `git push origin main`.
- If I skip the pull and the remote has moved on, the push is **rejected**:
  - `! [rejected] main -> main (fetch first)`
  - Fix: pull (fix any conflicts), then push again.

| Command | What it does |
|---|---|
| `git fetch` | Downloads new commits but does **not** change my files |
| `git pull` | `git fetch` **plus** a merge into my current branch |

- Use `fetch` to look first, and `pull` to update straight away.
- `Already up to date.` means nothing new was on the remote.
- Overwriting the remote with `git push --force` is covered in Part 12.

### Quick Reference

| Command | Purpose |
|---|---|
| `git remote -v` | Show remotes (empty = none connected) |
| `git remote add origin <url>` | Connect the repo to a remote and name it `origin` |
| `git remote set-url origin <url>` | Change the URL of an existing remote |
| `git remote remove origin` | Delete the remote connection |
| `git push -u origin main` | Upload `main` and set up tracking |
| `git push` | Upload new commits (once tracking is set) |
| `git pull origin main` | Download and merge new commits from `origin/main` |
| `git pull` | Same, once tracking is set |
| `git fetch` | Download new commits without merging |
| `git ls-remote origin` | Show what the remote has |
| `git branch -vv` | Show which remote branch each local branch tracks |

---
*Previous: Part 5. Next: Part 7 (branching).*
