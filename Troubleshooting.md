# Troubleshooting

## "No commits by … for the selected period"

The most common cause is a mismatched `developer.email`.

```bash
# list every author email in the repo
git -C /path/to/repo log --format='%ae' | sort -u
```

- Copy the exact address into `[developer] email` in `~/.git-chronos.toml`
- Commit under several addresses? Use a list:
  `email = ["a@x.com", "b@y.com"]` (case-insensitive)
- Also check the period: `--period week` covers only the last 7 days;
  try `--period custom --since YYYY-MM-DD` to widen it.

## "Not a Git repository: …"

The `PATH` argument must point at a directory containing `.git`
(the repo root or any subdirectory is not searched upwards — pass the root).

## Hours look too low

Only `HEAD` history is counted by default. Work on feature branches is
skipped — re-run with `--all`.

## Currency shows as code instead of a symbol

Windows consoles that can't encode `€`, `£` etc. (cp1251/cp1252) fall back
to the ISO code (`EUR25.00`). Cosmetic only — the Excel file keeps the
proper currency format. On UTF-8 terminals (Windows Terminal, VS Code,
most Linux/macOS shells) symbols render normally.

## `--period custom` errors

- `--since` is required: `--period custom --since 2026-10-01`
- Dates must be `YYYY-MM-DD`
- `--until` defaults to today and must not be earlier than `--since`

## Excel file won't open

The file is written to the **current directory** as
`invoice_<client>_<timestamp>.xlsx`. Check write permissions there —
running from a protected directory (e.g. `C:\Program Files`) fails.
