# CLI Reference

## `git-chronos init`

Creates `~/.git-chronos.toml` with defaults.

| Flag | Purpose |
|---|---|
| `--force` | Overwrite an existing config with defaults |

## `git-chronos status`

Validates the config file and prints current settings.

## `git-chronos analyze [PATH]`

Analyzes a repository (default: current directory).

| Flag | Values | Default | Purpose |
|---|---|---|---|
| `--period`, `-p` | `week`, `month`, `custom` | `month` | Reporting period: last 7 / 30 days or a custom range |
| `--since` | `YYYY-MM-DD` | — | Start date (required for `--period custom`) |
| `--until` | `YYYY-MM-DD` | today | End date (custom period) |
| `--export`, `-e` | `terminal`, `excel`, `csv`, `both` | `terminal` | Output format; `both` = terminal + Excel |
| `--currency`, `-c` | ISO code | config | Per-run currency override |
| `--rate`, `-r` | float | config | Per-run hourly rate override |
| `--all` | flag | off | Count commits on **all branches**, not only `HEAD` |

## Examples

```bash
# Terminal dashboard for the last 30 days
git-chronos analyze ~/projects/client-app

# Excel invoice + terminal report for the last week
git-chronos analyze ~/projects/client-app --period week --export both

# A custom billing period
git-chronos analyze ~/projects/client-app \
    --period custom --since 2026-10-01 --until 2026-10-31 --export excel

# Raw data for your own tooling
git-chronos analyze ~/projects/client-app --export csv

# Bill at a different rate/currency without touching the config
git-chronos analyze ~/projects/client-app --rate 40 --currency EUR

# Include every branch — unique commits are deduplicated by SHA
git-chronos analyze ~/projects/client-app --all --export both
```

## Exit codes

| Code | Meaning |
|---|---|
| `0` | OK (including "no commits found") |
| `1` | Config error / not a Git repository |
| `2` | Invalid flags (bad date, `--until` before `--since`, missing `--since`) |
