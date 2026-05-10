This page defines how we work together on Pynventory.

## Project management on GitHub

- [Issue tracker](https://github.com/blomma-dev/pynventory/issues)
- [Labels](https://github.com/blomma-dev/pynventory/labels)
- [Pynventory Development Status project board](https://github.com/users/blomma-dev/projects/2)

Keep the project board updated so it matches the status of your work.

See also: [Developer handbook](https://github.com/blomma-dev/pynventory/wiki/Developer-handbook), [FAQ](https://github.com/blomma-dev/pynventory/wiki/FAQ), [Contributing](https://github.com/blomma-dev/pynventory/wiki/Contributing)

## 1. Branch-based development

All work happens on branches. Never code or commit directly to `master`.

Branches should be connected to GitHub issues whenever possible.

Recommended flow:

1. Check if an issue already exists.
2. If no issue exists, create one.
3. Add the correct label.
4. Link the issue to the project board.
5. Create the branch from the issue's **Development** section.
6. Work on that branch.
7. Open a pull request back to `master`.

When GitHub creates the branch name automatically, keep the default name unless there is a clear reason to change it.

Manual branch names are also allowed when needed. Use:

- `feature/` for new functionality
- `fix/` for bug fixes
- `chore/` for cleanup, refactoring, or documentation

---

## 2. No direct pushes

Do not commit or push directly to `master`. Keep it clean and stable by sending every change through a pull request.

### Once the task is complete

- Push your branch to the remote (GitHub).
- Open a pull request.
- Fill in the pull request according to the [pull request expectations](https://github.com/blomma-dev/pynventory/wiki/Developer-handbook#6-pull-request-expectations).
- Assign at least one reviewer. Leaving it blank might slow the process.
- Wait for review.
- Once your code is reviewed, you either get a green light to merge or need to make changes.
- Feedback should be given as GitHub comments on the pull request or relevant code.
- Once you have permission to merge, you are free to proceed.
- When the merge is complete, delete the branch you were working on.

---

## 3. Reviewing code

At least one other contributor must review your pull request before it can be merged.

Reviews should check for:

- Does the code do what it says it does?
- Is it easy to follow?
- Are there any obvious bugs or edge cases?
- Does it follow the project's code style?
- Is the code well documented?

Use GitHub's review comments. Be clear and constructive.

---

## 4. Who can merge

### PRs to master branch

After approval, the pull request author merges their own pull request unless the team agrees otherwise.

---

## 5. Communication

Use GitHub Issues for ideas, bugs, tasks, feature requests, and branch creation. Team discussion currently happens on Discord, but may move to GitHub Discussions later.

- Ideas, bugs, and feature requests → open a GitHub issue: [Issues](https://github.com/blomma-dev/pynventory/issues)
- Pull request discussions → keep them on the PR page
- Quick questions → open an issue with the `question` label if it needs tracking or a documented answer

When you create an issue, add the most relevant label and link it to the project board.

Project board: [Pynventory Development Status](https://github.com/users/blomma-dev/projects/2)

Common labels:

- `bug` — something is broken
- `new feature` — new feature or improvement
- `documentation` — docs or wiki changes
- `question` — clarification needed
- `good first issue` — suitable for new contributors
- `help wanted` — extra attention is needed

Tag relevant people on GitHub or Discord if you need input so nothing gets missed.

---

## 6. Before you start coding

For all work, open a GitHub issue before you start coding.
This keeps the work visible and gives contributors a chance to weigh in before time is spent on code. It avoids wasted work and keeps the project moving in one direction.

Describe:

- what you want to change
- why it should be changed
- your rough idea for the approach

Then add the appropriate label and link the issue to the project board.

---

## 7. Constructive feedback

Code reviews are about the code, not the person.

- Be kind and specific in your feedback.
- Ask questions if something is unclear.
- Accept feedback graciously.

We are all here to learn and build something useful.

See also: [Code style and quality guide](https://github.com/blomma-dev/pynventory/wiki/Code-style-and-quality-guide), [Release guidelines](https://github.com/blomma-dev/pynventory/wiki/Release-guidelines)
