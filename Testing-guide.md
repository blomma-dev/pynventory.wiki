This page gives a simple checklist for testing Pynventory changes before opening a pull request.

## Before testing

Make sure you are on your feature branch:

```bash
git branch
```

Run the app from the repository root:

```bash
python -m pynventory.main
```

Install the project requirements before running automated tests:

```bash
pip install -r requirements.txt
```

Run the automated test suite from the repository root:

```bash
pytest
```

Pytest automatically discovers test files in `tests/` whose names start with `test_`.

## Basic smoke test

Use this checklist for most changes:

- start the app
- run `help`
- add a product
- list products
- modify a product
- delete a product
- try at least one invalid input
- exit the app cleanly

The app should not crash during normal use.

## Test adding a product

Check that:

- the app asks for the expected product information
- empty required values are handled correctly
- negative numbers are rejected where they should be rejected
- the product appears in the list after being added

## Test listing products

Check that:

- saved products are shown
- product values are readable
- the output is not confusing
- the app behaves reasonably if there are no products

## Test modifying a product

Check that:

- the app asks for a product ID
- the current values are shown
- changed values are saved
- unchanged values stay the same
- invalid IDs are handled
- `help`, `list`, and `exit` still behave correctly if supported in the modify flow

## Test deleting a product

Check that:

- the app asks for a product ID
- the app asks for confirmation before deleting
- confirming deletes the product
- cancelling does not delete the product
- invalid IDs are handled

## Test invalid input

Try inputs that users might accidentally type:

- empty text
- letters where a number is expected
- negative numbers
- unknown commands
- product IDs that do not exist

The app should show a useful message and continue running.

## Check Git status

Before committing, run:

```bash
git status
```

Only files related to your change should appear. Do not include local development files such as:

- `data/products.db`
- `__pycache__`
- `.ruff_cache`
- `.venv`

If `data/products.db` appears in your status, see the [Troubleshooting](Troubleshooting#dataproductsdb-appears-as-modified) page.

## What to write in the pull request

In the pull request template, describe what you tested. Example:

```text
I ran pytest and tested the changed behavior manually by starting the app, adding a product, listing products, modifying the product, deleting it, and trying invalid input for the changed command.
```

Be honest. If you did not test something, say so.

## Automated testing

Automated tests should cover behavior that is important or easy to break. The current test suite 
includes validation tests for non-negative numbers in `tests/test_validators.py`, and coverage for 
the `Product` class in `tests/test_models.py`.

Run the full suite with:

```bash
pytest
```

Use manual testing as well when a change affects the interactive CLI, database behavior, or another part of the application that the automated tests do not cover yet.

When adding a test:

- put it in the `tests/` directory
- name the file `test_<feature>.py`
- name test functions `test_<behavior>`
- test both accepted and rejected inputs where validation is involved
- keep each test focused on one behavior
