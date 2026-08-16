This page collects common problems and fixes. If something is still unclear, ask for help on GitHub or Discord.

## Python command not found

Try:

```bash
python3 --version
```

or:

```bash
py --version
```

If none of these work, Python may not be installed or may not be added to your system path.

## Virtual environment will not activate

Make sure the virtual environment exists:

```bash
python -m venv .venv
```

On Linux or macOS:

```bash
source .venv/bin/activate
```

On Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

If PowerShell blocks activation, your execution policy may need to be changed. Ask for help if you are unsure.

## Ruff command not found

Make sure your virtual environment is active. Then install requirements:

```bash
pip install -r requirements.txt
```

Try again:

```bash
ruff check .
```

## Pytest command not found

Make sure your virtual environment is active. Then install the project requirements:

```bash
pip install -r requirements.txt
```

Try again:

```bash
pytest
```

## App does not start

Check that:

- you are inside the project folder
- your virtual environment is active
- requirements are installed
- you are running `python -m pynventory.main` from the repository root

If the app prints an error, copy the full error message when asking for help.

## data/products.db appears as modified

The app uses a local SQLite database file named `data/products.db`. Running the app may change this file.

The `data/` folder is tracked with `data/.gitkeep`, but `data/products.db` is local development data. Do not include it in your pull request.

Before committing, check:

```bash
git status
```

If `data/products.db` appears, leave it unstaged.

## I committed the wrong file

If you accidentally staged a file but have not committed yet, unstage it:

```bash
git restore --staged data/products.db
```

If you already committed, ask for help before trying to fix Git history.

## I am on the wrong branch

Check your current branch:

```bash
git branch
```

The current branch has a `*` next to it. To switch branches:

```bash
git checkout branch-name
```

If you have uncommitted work, Git may stop you from switching branches. Ask for help if you are unsure what to do.

## Pull request has no linked issue

Pull requests should link to an issue. In the pull request description, include:

```text
Closes #12
```

Replace `12` with the correct issue number.

## My branch is behind master

If your branch is behind `master`, first make sure your work is committed. Then ask for help if you are not comfortable updating your branch yet.

Keeping branches up to date is normal, but it is better to ask than accidentally lose work. See the [Git commands](Git-commands#keeping-your-branch-up-to-date-with-master) page for how to update your branch.

## I am stuck

Being stuck is part of learning. When asking for help, include:

- what you were trying to do
- what command you ran
- what happened
- what you expected to happen
- any error message you saw

Clear questions are easier to answer.

## Can I work without an issue?

Usually, no. Create or find a GitHub issue before starting work. This keeps the project organized and gives others a chance to comment.

Small typo fixes may seem simple, but creating an issue is still preferred for transparency.

## Can I create my own issue?

Yes. If you find a bug, have an idea, or notice documentation that could be improved, create an issue. Use the correct template, describe the problem clearly, add the right label, and link the issue to the project board.

## Can I work on more than one issue?

It is better to finish one issue before starting another. Small focused work is easier to review and merge. If you want to work on multiple things, use separate branches and separate pull requests.

## Should I include data/products.db in my pull request?

No. `data/products.db` is local development data and should not be part of normal pull requests. If it appears in `git status`, do not stage or commit it.

## Do I need automated tests?

Yes. Run `pytest` before opening a pull request. Manual testing is still needed for interactive behavior or other areas that the automated suite does not cover yet.

## Where should project discussions happen?

- GitHub Issues for bugs, tasks, and feature ideas
- Pull request comments for code review
- Discord for quick discussion and coordination

If a decision affects the project long term, it should be documented in GitHub or the wiki.
