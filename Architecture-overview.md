This page describes the structure of the Pynventory codebase.

## Project layout

```
pynventory/
├── pynventory/          # Python package containing the app code
│   ├── __init__.py
│   └── main.py          # entry point: terminal CLI loop
├── data/                # local runtime data (gitignored except .gitkeep)
│   ├── .gitkeep
│   └── products.db      # local SQLite database (not committed)
├── tests/               # test package (expanding)
├── .github/             # issue templates, PR template, workflows
├── README.md
├── TODO.md
├── requirements.txt     # Python dependencies
├── ruff.toml            # Ruff formatter/linter configuration
└── .gitignore
```

## Key modules

- **main.py** — starts the terminal app, reads user commands, dispatches to the appropriate handler.
- **SQLite database** — stores inventory data in `data/products.db`. Created automatically on first run.

## Design notes

- The app is a single-user terminal program. No authentication, no networking.
- The database is local SQLite. Multi-user access is out of scope for current phases.
- See the [Project roadmap](https://github.com/blomma-dev/pynventory/wiki/Project-roadmap) for planned changes.

This page will be updated as the project grows and the module structure becomes more complex.
