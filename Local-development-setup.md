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
python main.py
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

The app uses SQLite.

The local database file is:

```text
products.db
```

This file contains local development data. It should not be included in pull requests.

If `products.db` appears in `git status`, do not commit it.

To create a fresh database, run:

```bash
python database.py
```

If you need to reset local development data, delete `products.db` and run `python database.py` again.

## Common setup problems

### Python command not found

Try `python3` instead of `python`.

You may also need to install Python or add it to your system path.

### Virtual environment will not activate

On Windows PowerShell, script execution settings may block activation.

See the activation command above. Ask for help if it still does not work. Do not spend too long stuck on environment setup.

### Ruff command not found

Make sure your virtual environment is active, then run:

```bash
pip install -r requirements.txt
```

### The app does not start

Check that:

- you are in the project folder
- the virtual environment is active
- requirements are installed
- you are running `python main.py`

If it still does not work, copy the error message and ask for help.
