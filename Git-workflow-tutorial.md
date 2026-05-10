This page is a step-by-step Git tutorial for Pynventory contributors.

If you already know Git, skip to the [quick reference in the Developer handbook](https://github.com/blomma-dev/pynventory/wiki/Developer-handbook#2-git-workflow---quick-reference).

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

More on commit messages in the [Developer handbook](https://github.com/blomma-dev/pynventory/wiki/Developer-handbook#4-commit-messages).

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

Fill in the description (see the [Developer handbook](https://github.com/blomma-dev/pynventory/wiki/Developer-handbook#6-pull-request-expectations)) and make sure to select a reviewer for the PR. Once ready, click submit.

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

See also: [Collaboration guidelines](https://github.com/blomma-dev/pynventory/wiki/Collaboration-guidelines), [Developer handbook](https://github.com/blomma-dev/pynventory/wiki/Developer-handbook), [Troubleshooting](https://github.com/blomma-dev/pynventory/wiki/Troubleshooting)
