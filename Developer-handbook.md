

## 1. Prerequisites

Make sure these are installed on your machine:

- **Python** 3.8 or newer
- **Git**

If you are unfamilliar with Git, please read the article below for a quick summary.

[What is git?](https://www.geeksforgeeks.org/git/what-is-git/)

Check your installed versions with:

```bash
python --version
git --version
```

---

## 2. Setting up your development environment

[Why do we use virtual environments and what are they?](https://pythonforengineers.com/blog/python-tip-always-use-a-virtual-environment/index.html)

### Create a virtual environment in project root folder

```bash
python -m venv .venv
```
OR if you get an error message:

```bash
python3 -m venv .venv
```

This creates a `.venv` folder in the project root. It is already in `.gitignore` so it will never be committed.


### Allow venv activation on Windows
_**NOTE:** This applies only for Windows_


Run **PowerShell** as admin and enter:

```
set-executionpolicy remotesigned
```



### Activate the virtual environment

**Linux / macOS:**

```bash
source .venv/bin/activate
```

**Windows (Command Prompt):**

```cmd
.venv\Scripts\activate
```

**Windows (PowerShell):**

```powershell
.venv\Scripts\Activate.ps1
```

Your terminal should now show `(.venv)` before the prompt. That means it is active.


### Install dependencies

[Click here to read about dependencies](https://realpython.com/ref/glossary/dependency/)

Install the project's development tools:

```bash
pip install -r requirements.txt
```

Currently this only includes Ruff, the formatter and linter. The project itself uses only the Python standard library.

---

## 3. Git workflow — full tutorial

This walks you through the full process, from cloning to having your code merged. If you already know git, skip ahead to the [quick reference](#4-git-workflow--quick-reference).


NOTE:
- master branch is the main "production" version
- development happens from development branch on individual branches
- create a branch before you make changes
- changes from your branch get merged to development, development gets merged to master once release happens


### If you don't have the repository yet

Clone the repository:

```bash
git clone https://github.com/blomma-dev/pynventory.git
cd pynventory
```

### Git branches

Read below more about branches

[Why we use branches?](https://www.w3schools.com/git/git_branch.asp)

The main branch of the repository is master.

Development work takes place from development.

```bash
git checkout master
git pull origin master
```

```bash
git checkout development
git pull origin development
```

Always start new work from an up-to-date `development`.
```bash
git fetch
git pull
```

Useful commands
```bash
git status
```

### Creating a branch

Name it after what you are doing. Use one of the prefixes below:

- `feature/` — new functionality
- `fix/` — bug fixes
- `chore/` — cleanup, refactoring, docs

Examples:

```bash
git checkout -b feature/search-by-name
git checkout -b fix/delete-confirmation
git checkout -b chore/refactor-functions
```

### Rule of thumb

Write code, test it manually, and commit as you go. Commit often with clear messages. You can use either VScode git, git through terminal or for example GitHub desktop. Whatever works for you.

### Staging and committing

Create commits often, for easy rollbacking if something goes wrong. If Git is used properly it has the advantages of restoring previous stages.

```bash
git add main.py (or whatever your modified file is named)
git commit -m "add search command"
```

Or stage everything:

```bash
git add .
git commit -m "add search command with partial name matching"
```

More on commit messages in [section 6](#6-commit-messages).

### Keeping your branch up to date

If someone merged something to `master` or `development` while you were working:

```bash
git checkout master
git pull origin master
git checkout your-branch
git merge master
```
OR

```bash
git checkout development
git pull origin development
git checkout your-branch
git merge development
```

Fix any conflicts, then commit the merge.

### Pushing your branch

```bash
git push origin your-branch
```

### Opening a pull request

Before opening a PR, make sure the work is tied to a GitHub issue when appropriate.

Recommended flow:

1. Open or find an issue
2. Add the correct label(s)
3. Link it to the [Pynventory Development Status](https://github.com/users/blomma-dev/projects/2) project board
4. Create your branch
5. Open a PR to `development`

A pull request (PR) is created once the item is considered ready.
Go to the repository on GitHub. You will see a banner suggesting you open a pull request for your recently pushed branch. Click it.

_**NOTE:** When creating a PR, make sure to select development as the receiving branch._

Fill in the description (see [section 8](#8-pull-request-expectations)) and make sure to select a reviewer for the PR. Once ready, click submit.

### Addressing review feedback

If the reviewer requests changes, make them on the same branch, commit, and push again. The pull request updates automatically.

### Definition of done

Once a pull request is approved it can (and should) be merged by the creator of the pull request, and then the old branch should be deleted. 

GitHub offers a button for this right on the merged PR page. _**IMPORTANT: Do not attempt to delete development or master branches**_

_**Once an item/task/branch is merged to develop, it can be considered done.**_

Locally, switch back to master and pull:

```bash
git checkout master
git pull origin master
```
OR

```bash
git checkout development
git pull origin development
```
---

## 4. Git workflow - quick reference


```bash
# Start fresh
git checkout master
git pull origin master

# Start from development
git checkout development
git pull origin development

# Branch and work
git checkout -b feature/your-thing
# ... write code ...
git add .
git commit -m "what you did"

# Push and PR
git push origin feature/your-thing
# ... open pull request on GitHub ...

# After merge
git checkout master
git pull origin master

OR

git checkout development
git pull origin development
```

---

## 5. Branch naming

Stick to these prefixes so anyone can tell what a branch is for at a glance:

|    Prefix      | Use for                    |
|----------------|----------------------------|
|   `feature/`   | New functionality          |
|   `fix/`       | Bug fixes                  |
|   `chore/`     | Refactoring, cleanup, docs |

Keep the name short and descriptive. Lowercase, hyphens for spaces.

Good:
- `feature/search-by-brand`
- `fix/empty-name-crash`
- `chore/split-functions-file`

Bad:
- `mybranch`
- `stuff`
- `FeatureSearchByBrand`

---

## 6. Commit messages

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

## 7. Code quality

### Ruff - The formatter

We use [Ruff](https://docs.astral.sh/ruff/) for formatting and linting. It is fast, minimal, and the built-in formatter in Zed. VSCode users can install the [Ruff extension](https://marketplace.visualstudio.com/items?itemName=charliermarsh.ruff). Pycharm users can download it from the marketplace.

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

**VSCode** — Install the Ruff extension and add this to your settings:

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

Your code should explain itself most of the time, but not everyone might have your skill level, therefore: 
- Comment your code
- Keep comments in simple language
- Keep comments polite
- Better quality comments -> better understanding of the codebase

You can make life easier for yourself by commenting your own code properly. Even if no one else will ever see it, you’ll see it, and that’s enough reason to make it right. You’re a developer after all, so your code should be easy for you to understand as well.

Avoid leaving commented-out code. If it is not used, delete it.

---

## 8. Pull request expectations

[Click here to read about pull requests](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests)

When you open a pull request, include:

1. **What you did** — a short summary of the change.
2. **Why** — what problem does it solve?
3. **Link to the `todo.md` item** — if your change relates to one.
4. **How you tested it** — what did you try to make sure it works?

Self-review checklist before submitting:

- [ ] I tested the change manually and it works.
- [ ] I checked for leftover debug prints.
- [ ] My branch is up to date with `master`.
- [ ] The code follows the project's style.

---

## 9. Testing the code

Right now testing is manual. Before opening a pull request:

- Run `python main.py` and try your feature.
- Try edge cases: empty input, wrong input, fast typing, whatever you can think of.
- Make sure existing commands still work.

Automated tests may be added later. When they are, they must pass before merging.

---

## 10. Database notes

The project uses SQLite for now as database, read  more about SQLite: [click here to read more about SQLite](https://www.sqlitetutorial.net/what-is-sqlite/).

- The database file is `products.db`. It is already in `.gitignore`. Do not commit it.
- To create a fresh database, run:

```bash
python database.py
```

- If you ever need to start over, delete `products.db` and run that command again.
