This page is to define how we work together on this project, best practice ways of working and more.

## Project management on GitHub

- [Issue tracker](https://github.com/blomma-dev/pynventory/issues)
- [Labels](https://github.com/blomma-dev/pynventory/labels)
- [Pynventory Development Status project board](https://github.com/users/blomma-dev/projects/2)

Make sure to always update the project tracker above to match the status of your work.

Before starting work, check for an existing issue first.
If you open a new issue, add the right label(s) and link it to the project board.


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

Do not commit / push towards `master`. The idea is that they stay clean and stable. Every change goes through a pull request.

### Once the task is complete

- Push your branch to the remote (GitHub).
- Open a pull request.
- Fill in the pull request according to [instructions](https://github.com/blomma-dev/pynventory/wiki/Developer-handbook#8-pull-request-expectations).
- Assign a reviewer (or many), leaving it blank might slow the process.
- Wait for review.
- Once your code is reviewed, you either get a green light to merge or need to fix the code.
- Any feedback will be given as comments and relevant code highlighted.
- Once you have permission to merge, you are free to proceed.
- When merge is complete, delete the branch you were working on.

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

### PR:s to master branch

The creator of the pull request.

---

## 5. Communication

We use GitHub Issues for ideas, bugs, tasks, feature requests and creating branches. Discussion is currently on Discord, might move into GH discussions.

- Ideas, bugs, and feature requests → open a GitHub issue: [Issues](https://github.com/blomma-dev/pynventory/issues)
- Pull request discussions → keep them on the PR page
- Quick questions → open an issue with the `question` label if it needs tracking or a documented answer

When you create an issue:

1. Add the most relevant label(s)
2. Link the issue to the project board: [Pynventory Development Status](https://github.com/users/blomma-dev/projects/2)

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
This keeps transparency in work done and contributors a chance to weigh in before time is spent on code. It avoids wasted work and keeps the project moving in one direction.

Describe:

- what you want to change
- why it should be changed
- your rough idea for the approach

Then add the appropriate label(s) and link the issue to the project board: [Pynventory Development Status](https://github.com/users/blomma-dev/projects/2)

---

## 7. Constructive feedback

Code reviews are about the code, not the person.

- Be kind and specific in your feedback.
- Ask questions if something is unclear.
- Accept feedback graciously.

We are all here to learn and build something useful.
