This page explains the day-to-day workflow for contributing to Pynventory.

Before using this handbook, make sure you can run the project locally:

- follow the [Local development setup](https://github.com/blomma-dev/pynventory/wiki/Local-development-setup) guide
- [configure your Git credentials](https://docs.github.com/en/account-and-profile/how-tos/email-preferences/setting-your-commit-email-address#setting-your-commit-email-address-on-github)

If you are unfamiliar with Git, read this short introduction first:

[What is Git?](https://www.geeksforgeeks.org/git/what-is-git/)

To configure your Git identity, replace the example values with your own information:

```bash
git config --global user.name "John Doe"
git config --global user.email johndoe@example.com
```

Do not use your personal email address if you want to keep it private. GitHub can provide a private email address for commits: [Setting up your commit email address](https://docs.github.com/en/account-and-profile/how-tos/email-preferences/setting-your-commit-email-address#setting-your-commit-email-address-on-github)

## 1. Git workflow - full tutorial

This walks you through the full process, from cloning to having your code merged. If you already know Git, skip ahead to the [quick reference](#2-git-workflow---quick-reference).

Note:

- development work starts from `master` and happens on individual branches
- branches should **only** be created from [issues](https://github.com/blomma-dev/pynventory/issues)
- to create a branch, you should [create a new issue](https://github.com/blomma-dev/pynventory/issues/new/choose)
- changes from your branch get merged to `master`
- release-ready versions get tagged for release


### If you don't have the repository yet

Clone the repository:

```bash
git clone https://github.com/blomma-dev/pynventory.git
cd pynventory
```

### Git branches

Read more about branches:

[Why we use branches?](https://www.w3schools.com/git/git_branch.asp)

The main branch of the repository is `master`.

```bash
git checkout master
git pull origin master
```

Always start new work from an up-to-date `master`.

```bash
git fetch
git pull
```

Useful command:

```bash
git status
```

### Creating a branch

The recommended way to create a branch is from a GitHub issue.

1. Open or find the issue for the work.
2. In the issue sidebar, find **Development**.
3. Click **Create a branch**.
4. Keep the suggested branch name unless there is a clear reason to change it.
5. Copy the commands GitHub shows.
6. Run those commands in your terminal.

This keeps branches connected to issues and makes the project easier to follow.

If you need to create a branch manually, use one of these prefixes:

- `feature/` - new functionality
- `fix/` - bug fixes
- `chore/` - cleanup, refactoring, documentation

Examples:

```bash
git checkout -b feature/search-by-name
git checkout -b fix/delete-confirmation
git checkout -b chore/refactor-functions
```

### Rule of thumb

Write code, test it manually, and commit as you go. Commit often with clear messages. You can use VS Code, Git in the terminal, GitHub Desktop, or another Git tool that works well for you.

### Staging and committing

Create commits often, so it is easier to roll back if something goes wrong. If Git is used properly, it makes it possible to restore earlier versions of your work.

```bash
git add pynventory/main.py (or whatever your modified file is named)
git commit -m "add search command"
```

Or stage everything:

```bash
git add .
git commit -m "add search command with partial name matching"
```

More on commit messages in [section 4](#4-commit-messages).

### Keeping your branch up to date

If someone merged something to `master` while you were working:

```bash
git checkout master
git pull origin master
git checkout your-branch
git merge master
```

Fix any conflicts, then commit the merge.

If you are new to Git or unsure how to handle a conflict, ask for help before continuing.

### Pushing your branch

```bash
git push origin your-branch
```

### Opening a pull request

Before opening a PR, make sure the work is tied to a GitHub issue, pull requests should always be linked to an issue.

Recommended flow:

1. Open or find an issue
2. Add the correct label(s)
3. Link it to the [Pynventory Development Status](https://github.com/users/blomma-dev/projects/2) project board
4. Create your branch
5. Open a PR to `master`

A pull request (PR) is created once the item is considered ready.
Go to the repository on GitHub. You will see a banner suggesting you open a pull request for your recently pushed branch. Click it.

Fill in the description (see [section 6](#6-pull-request-expectations)) and make sure to select a reviewer for the PR. Once ready, click submit.

Before opening a pull request, check:

- `git status` only shows files that belong to your change
- `data/products.db` is not included
- the app starts with `python -m pynventory.main` from the repository root
- you manually tested the behavior you changed
- Ruff has been run on your change
- the pull request links to the relevant issue

### Addressing review feedback

If the reviewer requests changes, make them on the same branch, commit, and push again. The pull request updates automatically.

### Definition of done

Once a pull request is approved it can (and should) be merged by the creator of the pull request, and then the old branch should be deleted. 

GitHub offers a button for this right on the merged PR page.

_**Once an item/task/branch is merged, it can be considered done.**_

Locally, switch back to master and pull:

```bash
git checkout master
git pull origin master
```

---

## 2. Git workflow - quick reference

```bash
# Start fresh
git checkout master
git pull origin master

# Branch and work
git checkout -b feature/your-thing

# Stage and commit
git add .
git commit -m "describe what you changed"

# Push and open a PR
git push origin feature/your-thing
```

After the pull request is merged:

```bash
git checkout master
git pull origin master
```
---

## 3. Branch naming

Branch names are automatically created when creating a branch from an [issue](https://github.com/blomma-dev/pynventory/issues).

---

## 4. Commit messages

### Naming your commit messages

A good commit message has:

- A short subject line (50 characters or less).
- Written in the imperative mood: "add search" not "added search" or "adds search".
- A blank line, then a longer description if the change needs explaining.

### Examples of commit messages

```
add search command with partial name matching
```

```
fix crash when deleting a product that does not exist

The program would raise an IndexError if you tried to
delete an ID that was not in the table. Now it checks
first and shows a clear message.
```

### What to avoid

- Vague messages like "update code" or "fix bug".
- Messages longer than 50 characters for the subject.
- Messages in past tense.

---

## 5. Code quality

### Ruff - The formatter

We use [Ruff](https://docs.astral.sh/ruff/) for formatting and linting. It is fast, minimal, and the built-in formatter in Zed. VS Code users can install the [Ruff extension](https://marketplace.visualstudio.com/items?itemName=charliermarsh.ruff). PyCharm users can download it from the marketplace.

Install Ruff:

```bash
pip install -r requirements.txt
```

Or directly:

```bash
pip install ruff
```

### Using Ruff

Format your code:

```bash
ruff format .
```

Check for issues:

```bash
ruff check .
```

Fix issues automatically:

```bash
ruff check --fix .
```

### Setting up Ruff in your editor

**VS Code** — Install the Ruff extension and add this to your settings:

```json
{
  "[python]": {
    "editor.defaultFormatter": "charliermarsh.ruff",
    "editor.formatOnSave": true
  }
}
```

**Zed** — Ruff is the default formatter for Python. No setup needed.

**PyCharm** — Install the [Ruff plugin](https://plugins.jetbrains.com/plugin/20574-ruff):

1. Go to **Settings → Plugins** and search for "Ruff".
2. Install and restart PyCharm.
3. Go to **Settings → Tools → Ruff**.
4. Check **Enabled** and set **Run on save** to `true`.
5. PyCharm will auto-detect the project's `ruff.toml`.

The project's `ruff.toml` file keeps formatting the same across all editors.

### Quality code and consistency

Look at what is already in the project and follow the same patterns:

- How functions are named: `snake_case`
- How classes are named: `PascalCase`
- How indentation works: 4 spaces
- How input validation is structured

When you add new code, match what is around it.

### Commenting your code

Your code should explain itself most of the time, but comments are helpful when they explain why something is done.

Use comments when they make the code easier to understand. Keep them short, simple, and polite.

Avoid leaving commented-out code. If it is not used, delete it.

---

## 6. Pull request expectations

[Click here to read about pull requests](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests)

When you open a pull request, include:

1. **What you did** — a short summary of the change.
2. **Why** — what problem does it solve?
3. **Link to the relevant issue**.
4. **How you tested it** — what did you try to make sure it works?

Self-review checklist before submitting:

- [ ] I tested the change manually and it works.
- [ ] I checked for leftover debug prints.
- [ ] My branch is up to date with `master`.
- [ ] The code follows the project's style.

---

## 7. Testing the code

Right now testing is manual. Before opening a pull request:

- Run `python -m pynventory.main` from the repository root and try your feature.
- Try edge cases: empty input, wrong input, fast typing, whatever you can think of.
- Make sure existing commands still work.

Automated tests may be added later. When they are, they must pass before merging.

---

## 8. Database notes

The project uses SQLite for now.

- The database file is `data/products.db`.
- `data/products.db` is local development data and should not be committed.
- The `data/` folder is kept in Git with `data/.gitkeep`.
- If `data/products.db` appears as modified in Git after running the app, do not include it in your pull request.
- To create a fresh database, run the app from the repository root:

```bash
python -m pynventory.main
```

If you need to start over, delete your local `data/products.db` file and run the command again.
