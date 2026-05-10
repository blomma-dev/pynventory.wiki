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

## 1. Git workflow

For a step-by-step Git tutorial, see the [Git workflow tutorial](https://github.com/blomma-dev/pynventory/wiki/Git-workflow-tutorial).

The quick reference below covers the essentials.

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

See the [Manual testing guide](https://github.com/blomma-dev/pynventory/wiki/Manual-testing-guide) for a full checklist.

Automated tests are planned. See the [Automated testing](https://github.com/blomma-dev/pynventory/wiki/Automated-testing) page for current status.

---

## 8. Database notes

The project uses SQLite. The database file `data/products.db` contains local development data and must never be committed.

If `data/products.db` appears in `git status`, do not stage or commit it. For more detail and common problems, see the [Troubleshooting](https://github.com/blomma-dev/pynventory/wiki/Troubleshooting#dataproductsdb-appears-as-modified) page.
