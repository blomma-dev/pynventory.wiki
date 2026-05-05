# Collaboration guidelines

this page is to define how we work together on this project, best practice ways of working and more.


## 1. Branch-based development

All work happens on branches. Never code or commit directly on `master` or `development`. 

Create a branch for each task:

```
git checkout -b "feature/your-new-feature"
```

When the work is done, open a pull request to merge it back.

[Why we use branches?](https://www.w3schools.com/git/git_branch.asp)

---

## 2. No direct pushes to master or development

`master` and `development` stays clean and stable. Every change goes through a pull request.

## 2.1 When you feel you are done with the task

- Push your branch to the remote (GitHub).
- Open a pull request.
- Fill in the pull request according to instruction [Instructions](https://github.com/blomma-dev/pynventory/wiki/Developer-handbook#8-pull-request-expectations)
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

## 3.1 Who can merge

### PR:s to development branch:

The creator of the pull request.

### PR:s to master branch:**

Right now only the maintainer merges pull requests. This keeps things controlled while the project is young.
As contributors gain experience, they may earn merge access too. If that sounds like you, you are free to bring it up with the maintainer.

---

## 4. Communication

- **Ideas, bugs, and feature requests** → post in the development/issues channel on Discord.
- **Pull request discussions** → keep them on the PR page, you are free to ping people on Discord to gain their attention.
- **Quick questions** → post in appropriate channel on Discord.

Tag relevant people so nothing gets missed. You can tag people on GitHub and Discord.

---

## 5. Discuss before you start coding

For anything bigger than a small fix, post on discord. Describe what you want to do and why.

This gives everyone (or those who are active) a chance to weigh in before time is spent on code. It avoids wasted work and keeps the project moving in one direction.

---

## 6. Constructive feedback

Code reviews are about the code, not the person.

- Be kind and specific in your feedback.
- Ask questions if something is unclear.
- Accept feedback graciously.

We are all here to learn and build something useful.
