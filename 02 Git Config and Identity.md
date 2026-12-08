# GIT (Part 2): Config and Identity

### Checking and Setting Your Identity: `git config`

- Every commit records an **author name and email**. Git reads them from its configuration.
- Check them in the same Git Bash terminal (works inside or outside a repo):
  - `git config user.name` → shows the name that will be used
  - `git config user.email` → shows the email that will be used
- If a command prints **nothing**, that value is **not set**.
  - Trying to commit without it fails with: `Please tell me who you are`.
- `git config --list` shows all settings (look for `user.name=...` and `user.email=...`).
- `git config --list --show-origin` also shows **which file** each setting comes from.

#### The Three Levels of Configuration

| Level | Flag | Applies to | Stored in |
|---|---|---|---|
| System | `--system` | Every user on the computer | Git's install folder |
| Global | `--global` | All repos of the current user | `C:\Users\<you>\.gitconfig` |
| Local | `--local` | Only the current repo | `.git/config` inside the repo |

- **Local overrides global, and global overrides system.**
- Check one level, e.g. `git config --global user.name` or `git config --local user.email` (`--local` only works inside a repo).

#### Setting Your Identity

- Once for all projects (recommended):
  - `git config --global user.name "Your Name"`
  - `git config --global user.email "you@example.com"`
- For **only this repo** (overrides global):
  - `git config user.name "Your Name"`
  - `git config user.email "you@example.com"`
- Put the name in **quotes** if it contains spaces.
- Optional but recommended, so new repos start on `main`:
  - `git config --global init.defaultBranch main`

#### Important Notes

- The email should **match an email on your GitHub account**, otherwise commits are not linked to your profile (no avatar or contribution credit).
  - To keep your real email private, GitHub offers a `noreply` address in its email settings.
- Name and email are used **only at commit time**, so set them **before the first commit**.
- A change affects **future commits only**. Old commits keep their old name and email, locally and on GitHub. Changing old ones means rewriting history, which is an advanced topic.
- `user.email` is only the label on commits. It is **not** your GitHub login. Which GitHub account `git push` uses is handled by saved credentials (Windows Credential Manager, see Part 6).

### Changing or Removing an Email (or Name)

#### Step 1: Find Where the Old Email Is Stored

- `git config --list --show-origin | grep user`
- `C:/Users/<you>/.gitconfig` → **global** level. `.git/config` → **local** level (only this repo).
- You must change it at the **same level** where it is stored.

#### Step 2: Switch to the New Email

- **Easiest: overwrite it** (no need to remove first):
  - `git config --global user.email "new-email@example.com"`
  - For only this repo: `git config --local user.email "new-email@example.com"`
  - Name: `git config --global user.name "New Name"`
- **Remove it completely:**
  - `git config --global --unset user.email` (or `--local`)
  - The name works the same way: `git config --global --unset user.name`
  - Then set the new one with the commands above.

#### Step 3: Verify

- `git config user.email` → should print the new email.
- `git config --list --show-origin | grep user` → should show only the new value, from the file you expect.
- If it still shows the old email after changing global, a **local** value is overriding it: `git config --local --unset user.email`.

### Editing `~/.gitconfig` Directly (and Vim)

- `git config --global --edit` opens the global config file in **Vim**, the default editor in Git Bash. Example of the file:

```ini
[gui]
	recentrepo = C:/Users/hp/Downloads/some-project
[user]
	name = your-name
	email = old-email@example.com
	gmail = other-email@example.com
[init]
	defaultBranch = main
```

- Only `user.name` and `user.email` are used for commits.
  - A custom key such as `gmail = ...` is **ignored** by Git (it is just stored text). To use that address for commits, the key must be named `email`.
- **Commands are safer than hand-editing**, because there is no risk of breaking the file's format:
  - `git config --global --unset user.email`, then `git config --global user.email "your-other-email@example.com"`
  - Remove an unused key: `git config --global --unset user.gmail`
  - Verify: `git config --global --list`

#### Basic Vim Survival Guide

- Vim has **modes**. You start in **Normal mode**, where typing does not insert text. Move with the **arrow keys**.

| Keys | Purpose |
|---|---|
| `dd` | Delete the current line (cursor on the line, Normal mode) |
| `i` | Enter Insert mode (`-- INSERT --` shows at the bottom), then type or delete normally |
| `Esc` | Back to Normal mode |
| `u` | Undo (Normal mode) |
| `Esc`, then `:wq` + `Enter` | Save and quit |
| `Esc`, then `:q!` + `Enter` | Quit without saving |

- If the terminal looks stuck, you are probably still inside Vim: press `Esc`, then `:q!` and `Enter`.
- Highlighted text in Vim (like `email`) is usually a leftover **search highlight**. It does not change the file.

### Does the Order of `git init`, `.gitignore` and `git config` Matter?

- **No.** These three are independent, so any order works.
- `git config --global` lives in the user account's `.gitconfig`, **not** inside the repo, so it does not care whether a repo exists yet.
- `git init` and `touch .gitignore` only create the `.git` folder and an empty file. They do not use the name or email.
- A repo created before changing the config uses the **new** values for all future commits.
- The `.gitignore` side (rules must be in place before `git add`) is covered in Part 3.

#### Recommended Order for a New Project

1. `cd "project folder"`
2. `git init`
3. Create and fill `.gitignore`
4. `git config user.name` and `git config user.email` (set them if empty)
5. `git add` and `git commit`

### Does Removing an Email from Git Config Affect GitHub?

- **No.** `git config` only changes a text file on **your own computer**. Git and GitHub are separate:
  - **Git config** = the name and email stamped on commits you make locally.
  - **GitHub account** = your online profile, login and the list of emails added to it.
- Removing or changing `user.email` does **not** contact GitHub, change anything on the website, remove the email from your account settings, or change which account you push with.
- **Future commits** use the new email. **Old commits** keep the old one, including commits already pushed.
- To remove it from GitHub too (a separate step on the website): profile picture → **Settings** → **Emails**, then remove it or choose the primary one.
  - Same page: **Keep my email addresses private** hides your real email on the site, and **Block command line pushes that expose my email** rejects pushes made with a private email.
  - Removing an email on GitHub does **not** change your local Git config. Do both separately.
- **Why it matters:** GitHub links a commit to your profile by matching the commit's email to an email on your account. With no match, the commit is saved but **not linked**.

### Common `git config` Mistakes

- **Missing space before the value** (command silently does nothing):
  - Wrong: `git config --global --unset user.email"old@example.com"`
  - Right: `git config --global --unset user.email`
- **Reading a value:** do not put `--` before the key.
  - Wrong: `git config --user.gmail` → `unknown option`
  - Right: `git config user.gmail`
- **Local overrides global.** If `git config --global user.email` and `git config user.email` differ, the repo has its own local email.
  - Find the source: `git config --show-origin user.email` (local file `.git/config`, global file `~/.gitconfig`).

### Checking That an Email Is Gone from Every Level

- Global only: `git config --global --list` (no `user.email` line = removed there).
- **All levels at once:** `git config --list --show-origin | grep -i part-of-the-email`
  - Use a piece of the address, e.g. the text before the `@`. `-i` ignores upper and lower case.
  - **No output** = that text is not in any config file.
- The flag is **one word**: `--show-origin`. `--show -origin` fails with `error: ambiguous option: show (could be --show-scope or --show-names)`.
- Each repo can have its **own local** email in `.git/config`. Check inside that repo: `git config --local --list`.
- With the global email removed: a repo with a **local** email still commits normally. A repo with **no** email at any level fails with `Author identity unknown`, `*** Please tell me who you are.` and `fatal: unable to auto-detect email address`.
  - Fix: `git config --global user.email "you@example.com"`, then verify with `git config --global --list`.

### Quick Reference

| Command | Purpose |
|---|---|
| `git config user.name` / `user.email` | Show the current name / email |
| `git config --list` | Show all settings |
| `git config --list --show-origin` | Show settings and the file each comes from |
| `git config --list --show-origin \| grep -i text` | Search every level for some text |
| `git config --global --list` / `--local --list` | Show one level only |
| `git config --global user.name "Name"` | Set the name for all repos |
| `git config --global user.email "mail"` | Set (or overwrite) the email for all repos |
| `git config --local user.email "mail"` | Set the email for this repo only |
| `git config --global --unset user.email` | Remove the global email (`--local` for the repo) |
| `git config --show-origin user.email` | Show the active email and its source file |
| `git config --global --edit` | Open the global config file |

| Action | Changes your computer | Changes GitHub |
|---|---|---|
| `git config --global --unset user.email` | Yes | No |
| `git config --global user.email "new"` | Yes | No |
| Removing an email in GitHub Settings → Emails | No | Yes |

---
*Previous: Part 1. Next: Part 3 (init, status, .gitignore).*
