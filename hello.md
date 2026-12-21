# Learn Git

Git is a version control system. It records the history of your project so you can review changes, undo mistakes and work with others. GitHub is a website that hosts Git repositories.

## 1. Setup

```bash
git --version
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

## 2. Core idea

| Area | What it holds |
|---|---|
| Working directory | The files you are editing |
| Staging area | Changes chosen for the next commit |
| Local repository | Saved commits on your computer |
| Remote repository | The copy on GitHub |

## 3. Start a repository

Create a new one:

```bash
git init
```

Or copy an existing one:

```bash
git clone https://github.com/USERNAME/REPO-NAME.git
cd REPO-NAME
```

## 4. Daily workflow

```bash
git status                  # see what changed
git diff                    # see unstaged edits
git add file.py             # stage one file
git add .                   # stage everything in this folder
git commit -m "Add login"   # save a snapshot
git pull                    # get others' changes
git push                    # upload your commits
```

## 5. View history

```bash
git log --oneline --graph
git show COMMIT_ID
```

## 6. Branches

A branch lets you work on a feature without disturbing `main`.

```bash
git switch -c feature-login   # create and switch
git push -u origin feature-login
git switch main
git merge feature-login
git branch -d feature-login
```

## 7. Merge conflicts

A conflict happens when Git cannot combine two changes. The file will contain markers:

```text
<<<<<<< HEAD
your version
=======
incoming version
>>>>>>> feature-login
```

Edit the file to keep what you want, remove the markers, then run:

```bash
git add file.py
git commit
```

## 8. Undo mistakes

```bash
git restore --staged file.py   # unstage
git restore file.py            # discard edits (cannot be undone)
git commit --amend             # fix the last commit, if not yet pushed
git revert COMMIT_ID           # undo a commit safely
```

## 9. Ignore files

List files Git should not track in `.gitignore`:

```text
__pycache__/
*.pyc
.venv/
.env
```

Never commit passwords or tokens.

## 10. Practice

1. Create a folder and run `git init`.
2. Add a `README.md` and commit it.
3. Create a branch, edit the file and commit.
4. Merge the branch into your main branch.
5. Push the project to an empty GitHub repository:

```bash
git remote add origin https://github.com/USERNAME/REPO-NAME.git
git push -u origin HEAD
```
