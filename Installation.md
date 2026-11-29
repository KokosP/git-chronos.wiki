# Installation

Git-Chronos requires **Python 3.10+** and a Git repository to analyze.

## From PyPI (recommended)

```bash
pip install git-chronos
```

## From GitHub

```bash
pip install git+https://github.com/KokosP/git-chronos.git
```

## From source

```bash
git clone https://github.com/KokosP/git-chronos.git
cd git-chronos
pip install -e .
```

For development (includes the test suite):

```bash
pip install -e ".[dev]"
```

## Verify

```bash
git-chronos --help
git-chronos init      # writes ~/.git-chronos.toml
git-chronos status    # validates and shows your settings
```

## Dependencies

Installed automatically: `typer`, `GitPython`, `toml`, `rich`, `openpyxl`.
No network access, accounts, API keys or external services are needed
at runtime — analysis is 100% local.
