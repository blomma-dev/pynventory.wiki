This page covers how we work together on Pynventory: the Git workflow, collaboration rules, and common scenarios you will encounter.

## Before you start

- [Set up the project locally](Getting-started)
- [Configure your Git identity](https://docs.github.com/en/account-and-profile/how-tos/email-preferences/setting-your-commit-email-address#setting-your-commit-email-address-on-github)

To configure your Git identity:

```bash
git config --global user.name "Your Name"
git config --global user.email "your-email@example.com"
```

Use a private email if you want to keep your address hidden. GitHub provides one: [GitHub private email](https://docs.github.com/en/account-and-profile/how-tos/email-preferences/setting-your-commit-email-address#setting-your-commit-email-address-on-github).

---

## How we work

### Branch-based development

All work happens on branches. Never code directly to `master`.

Recommended flow:

1. Check if an issue already exists.
2. If no issue exists, create one.
3. Add the correct label.
4. Link the issue to the [project board](https://github.com/users/blomma-dev/projects/2).
5. Create the branch from the issue's **Development** section.
6. Work on that branch.
7. Open a pull request back to `master`.

### No direct pushes to master

Every change goes through a pull request.

### Before you start coding

Open a GitHub issue before writing code. This keeps work visible and avoids wasted effort. Describe:

- what you want to change
- why it should be changed
- your rough idea for the approach

Then add the appropriate label and link the issue to the project board.

---

## Git tutorial

### If you do not have the repository yet

```bash
git clone https://github.com/blomma-dev/pynventory.git
cd pynventory
```

### Always start from an up-to-date master

```bash
git checkout master
git pull origin master
```

### Creating a branch

The recommended way is from a GitHub issue:

1. Open the issue.
2. In the issue sidebar, find **Development**.
3. Click **Create a branch**.
4. Keep the default branch name.
5. Copy and run the commands GitHub shows.

Manual branch names use these prefixes:

- `feature/` - new functionality
- `fix/` - bug fixes
- `chore/` - cleanup, refactoring, documentation

Examples:

```bash
git checkout -b feature/search-by-name
git checkout -b fix/delete-confirmation
git checkout -b chore/refactor-functions
```

### Staging and committing

Commit often with clear messages:

```bash
git add .
git commit -m "add search command with partial name matching"
```

### Commit messages

A good commit message:

- has a short subject line (50 characters or less)
- is written in the imperative mood: "add search" not "added search"
- has a blank line, then a longer description if needed

Good example:

```
fix crash when deleting a product that does not exist

The program would raise an IndexError if you tried to
delete an ID that was not in the table. Now it checks
first and shows a clear message.
```

Avoid vague messages like "update code" or "fix bug".

### Pushing your branch

```bash
git push origin your-branch
```

### Opening a pull request

Before opening a PR:

- `git status` only shows files that belong to your change
- `data/products.db` is not included
- the app starts with `python -m pynventory.main`
- you manually tested the behavior you changed
- Ruff has been run
- the pull request links to the relevant issue

Go to the repository on GitHub. You will see a banner suggesting you open a pull request. Fill in the template and select a reviewer.

### Addressing review feedback

Make changes on the same branch, commit, and push again. The pull request updates automatically.

### Definition of done

Once a pull request is approved, the author merges it and deletes the old branch.

```bash
git checkout master
git pull origin master
```

---

## Common and advanced Git help

These are common situations you may encounter while working on this project. Beginners only need the basic branch, commit, push, and pull request flow at first.

### Keeping your branch up to date with master

If someone merged something to `master` while you were working, you should update your branch.

**Option 1: Merge (recommended for beginners)**

```bash
git checkout master
git pull origin master
git checkout your-branch
git merge master
```

If there are conflicts, fix them, then commit the merge.

**Option 2: Rebase (cleaner history)**

```bash
git checkout master
git pull origin master
git checkout your-branch
git rebase master
```

Rebase rewrites your branch history to place your commits on top of the latest `master`. This produces a cleaner, linear history.

**When to use which:**

- Use **merge** if you are new to Git or unsure. It is safer and easier to undo.
- Use **rebase** if you want a clean history and are comfortable with Git. Never rebase a branch that someone else is also working on.

### Resolving merge conflicts

A conflict happens when Git cannot automatically combine changes. Here is how to handle it:

1. Git will tell you which files have conflicts. Run:

```bash
git status
```

2. Open the conflicted file. You will see markers like this:

```
<<<<<<< HEAD
your changes
=======
changes from master
>>>>>>> master
```

3. Edit the file to keep the correct code. Remove the `<<<<<<<`, `=======`, and `>>>>>>>` markers.

4. Stage and commit the resolved file:

```bash
git add path/to/resolved-file.py
git commit -m "resolve merge conflict in resolved-file.py"
```

5. If you were rebasing, continue:

```bash
git rebase --continue
```

If you get stuck, ask for help. It is better to ask than to lose work.

### Undoing mistakes

**Unstage a file (not yet committed):**

```bash
git restore --staged data/products.db
```

**Discard changes in a file (not yet staged):**

```bash
git restore path/to/file.py
```

**Amend the last commit (fix a mistake in your most recent commit):**

```bash
git add corrected-file.py
git commit --amend
```

This replaces your last commit with a new one. Only use this on commits that have not been pushed yet.

**Undo a commit you already pushed:**

```bash
git revert <commit-hash>
```

This creates a new commit that undoes the changes. It is safe for shared branches.

**Reset to a previous state (dangerous, only on local branches):**

```bash
git reset --hard <commit-hash>
```

This throws away all commits after the specified one. Never do this on a branch others are using.

### Stashing work (context switching)

Sometimes you need to switch branches but have unfinished changes. Use `git stash`:

```bash
git stash
```

This saves your changes and gives you a clean working directory. Switch branches, then come back:

```bash
git checkout your-branch
git stash pop
```

`git stash pop` restores your changes and removes them from the stash. If you want to keep them in the stash, use `git stash apply` instead.

Check your stashed changes:

```bash
git stash list
```

### Recovering from a bad rebase with reflog

If a rebase goes wrong, `git reflog` can save you. The reflog records every change to your branch tips, even if commits seem lost.

```bash
git reflog
```

You will see something like:

```
a1b2c3d HEAD@{0}: rebase: some commit
e4f5g6h HEAD@{1}: rebase (start): some commit
h7i8j9k HEAD@{2}: commit: your last good commit
```

Find the commit you want to return to, then:

```bash
git reset --hard h7i8j9k
```

This restores your branch to that point. The reflog is your safety net. Do not panic if you lose work during a rebase.

### Checking what changed

**See what files changed:**

```bash
git status
```

**See the actual changes:**

```bash
git diff
```

**See changes in a specific file:**

```bash
git diff path/to/file.py
```

**See your commit history:**

```bash
git log --oneline -n 10
```

**See what changed in a specific commit:**

```bash
git show <commit-hash>
```

---

## Code review

At least one other contributor must review your pull request before it can be merged. Reviews catch bugs, improve code quality, and help everyone learn.

### Step-by-step review workflow

1. **Read the PR description and linked issue** - Understand what the change is supposed to do and why.
2. **Check out the branch locally and test it** - Don't just read the diff. Run the code and verify the feature or fix works as described. See [Testing a PR locally](#testing-a-pr-locally) below.
3. **Review the code on GitHub** - Use GitHub's web interface to leave line-specific comments. See [Using GitHub's review UI](#using-githubs-review-ui) below.
4. **Submit your review** - Choose one of three options:
   - **Approve** - The code looks good and is ready to merge.
   - **Comment** - You have questions or minor suggestions but no blockers.
   - **Request changes** - You found issues that must be addressed before merging.

### Testing a PR locally

You should always test a pull request on your own machine before approving it.

**Using the GitHub CLI (recommended):**

```bash
gh pr checkout <pr-number>
```

This fetches the branch and switches to it in one step. Run `gh pr list` to see open PRs and their numbers.

**Using Git directly:**

```bash
git fetch origin <branch-name>
git checkout -b <branch-name> origin/<branch-name>
```

Once you have the branch checked out:

1. Run the app: `python -m pynventory.main`
2. Test the feature or fix described in the PR
3. Run the linter and tests if applicable
4. When done, switch back to master: `git checkout master`

### Using GitHub's review UI

GitHub lets you highlight specific lines of code and leave comments on them.

1. Open the pull request on GitHub and click the **Files changed** tab.
2. Hover over a line number. A blue **+** button will appear. Click it to highlight that single line, or click and drag to highlight a range of lines.
3. A comment box will appear. Write your feedback and click **Start a review**.
4. Repeat for any other lines you want to comment on. All your comments are grouped together until you submit.
5. When you are done, click the **Review changes** button in the top right. Write a short summary, select **Approve**, **Comment**, or **Request changes**, then click **Submit review**.

**Tips:**

- Use inline comments for specific code questions.
- Use the summary for overall impressions.
- If you are unsure about something, ask a question instead of making a statement.

### Review checklist

Before submitting your review, ask yourself:

- Does the app start without errors on this branch?
- Does the feature or fix work as described in the issue?
- Are there any obvious bugs, typos, or edge cases?
- Is the code readable and consistent with the [Code style guide](Code-style-guide)?
- Are variable and function names clear?
- Is the code well documented where needed?
- Does the PR only contain changes relevant to the issue?

### Who can merge

After approval, the pull request author merges their own pull request unless the team agrees otherwise.

### Constructive feedback

Code reviews are about the code, not the person.

- Be kind and specific in your feedback.
- Ask questions if something is unclear.
- Accept feedback graciously.

We are all here to learn and build something useful.

---

## Communication

- Ideas, bugs, and feature requests -> [GitHub Issues](https://github.com/blomma-dev/pynventory/issues)
- Pull request discussions -> keep them on the PR page
- Quick questions -> open an issue with the `question` label
- Team discussion -> Discord

Common labels:

- `bug` - something is broken
- `new feature` - new feature or improvement
- `documentation` - docs or wiki changes
- `question` - clarification needed
- `good first issue` - suitable for new contributors
- `help wanted` - extra attention is needed

Keep the [project board](https://github.com/users/blomma-dev/projects/2) updated so it matches the status of your work.

---

## Database note

The project uses SQLite at `data/products.db`. This file contains local development data and must never be committed. If it appears in `git status`, leave it unstaged. See [Troubleshooting](Troubleshooting#dataproductsdb-appears-as-modified) for help.
