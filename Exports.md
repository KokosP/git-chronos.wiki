# Exports

Git-Chronos produces three report formats via `--export`.

## Terminal (`--export terminal`)

A Rich dashboard printed to the console: summary panel, per-day table with
activity bars, per-task hours breakdown and the invoice total. On terminals
that cannot encode Unicode (e.g. cp1251), bars and currency symbols fall
back to ASCII/codes automatically.

## Excel (`--export excel`)

Writes `invoice_<client>_<YYYYMMDD-HHMM>.xlsx` into the current directory.

- Header fill `#34495E`, white bold header text
- Alternating row fill `#ECF0F1`
- Dates as `YYYY-MM-DD`, hours as `0.0`, money in the configured currency format
- Amount column uses live formulas (`=hours*rate`) per row
- Totals row uses `SUM(...)` formulas — edit hours/rate and totals recalc
- Contractor/client block built from the `reporting` config section

## CSV (`--export csv`)

Writes `git-chronos-report-<YYYYMMDD-HHMMSS>.csv` — one row per day:

```csv
date,sessions,hours,rate,amount,tasks
2026-10-14,2,3.50,25.00,87.50,"backend, api"
```

- `tasks` holds the day's task prefixes, comma-joined
- Files are saved with a UTF-8 BOM (`utf-8-sig`) so Excel opens them
  with the right encoding out of the box

## `both`

`--export both` produces the terminal dashboard **and** the Excel invoice
in one run. (`csv` is a standalone format and is not part of `both`.)

## Output locations

- Terminal: stdout
- Excel / CSV: the **current working directory** (not the analyzed repo)
