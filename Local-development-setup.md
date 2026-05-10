This page explains how to set up Pynventory on your own computer.

The goal is to get the app running locally so you can test changes before opening a pull request.

## Requirements

You need:

- Python 3.8 or newer installed
- Git installed
- access to the Pynventory repository
- a terminal or command prompt

If you are new to Python or Git, see the [Useful links](https://github.com/blomma-dev/pynventory/wiki/Useful-links) page.

Check your installed versions:

```bash
python --version
git --version
```

If `python` does not work, try:

```bash
python3 --version
```

## Clone the repository

Open your terminal and run:

```bash
git clone https://github.com/blomma-dev/pynventory.git
cd pynventory
```

Run the commands in this guide from the repository root.

The current project structure is:

- `pynventory/` - Python package containing the app code
- `data/` - local runtime data folder, with `data/.gitkeep` tracked
- `tests/` - test package/folder
- `.github/` - GitHub issue templates, pull request template, and workflows
- `README.md`, `TODO.md`, `requirements.txt`, `ruff.toml`, and `.gitignore` - project files

## Create a virtual environment

Create a virtual environment:

```bash
python -m venv .venv
```

If `python` does not work, try:

```bash
python3 -m venv .venv
```

## Activate the virtual environment

On Linux or macOS:

```bash
source .venv/bin/activate
```

On Windows PowerShell:

```powershell
.venv\Scripts\Activate.ps1
```

If PowerShell blocks activation, run PowerShell as administrator and enter:

```powershell
set-executionpolicy remotesigned
```

On Windows Command Prompt:

```cmd
.venv\Scripts\activate.bat
```

When the virtual environment is active, your terminal usually shows `(.venv)` near the prompt.

## Install requirements

Install the project requirements:

```bash
pip install -r requirements.txt
```

The project currently uses Ruff for formatting and linting.

## Run the app

Start the app:

```bash
python -m pynventory.main
```

You should see the terminal app start and accept commands.

Useful commands inside the app:

- `help`
- `add`
- `list`
- `mod`
- `del`
- `exit`

## Run Ruff

Before opening a pull request, check your code with Ruff:

```bash
ruff check .
```

To format code with Ruff:

```bash
ruff format .
```

Only format files that are part of your change.

## Database file

The app uses SQLite. The local database file is `data/products.db`.

This file contains local development data. It must not be included in pull requests.

If `data/products.db` appears in `git status`, do not commit it. See [Troubleshooting](https://github.com/blomma-dev/pynventory/wiki/Troubleshooting#dataproductsdb-appears-as-modified) for more detail.

To create a fresh database, run the app from the repository root:

```bash
python -m pynventory.main
```

If you need to reset local development data, delete `data/products.db` and run the command again.

## Common setup problems

See the [Troubleshooting](https://github.com/blomma-dev/pynventory/wiki/Troubleshooting) page for common problems and fixes.

### Python command not found

Try `python3` instead of `python`.

You may also need to install Python or add it to your system path.

### The app does not start

Check that:

- you are in the project folder
- the virtual environment is active
- requirements are installed
- you are running `python -m pynventory.main` from the repository root

If it still does not work, copy the error message and ask for help.
