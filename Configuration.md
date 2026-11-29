# Configuration

Git-Chronos reads a single TOML file: **`~/.git-chronos.toml`**
(created by `git-chronos init`).

## Full example

```toml
[developer]
name = "Jane Doe"
email = "jane@example.com"

[finance]
currency = "USD"
hourly_rate = 25.0

[algorithm]
session_gap_hours = 2.0
first_commit_buffer_mins = 30

[reporting]
company_name = "Freelance Inc."
client_name = "Best Customer LLC"
```

## Keys

| Section | Key | Type | Default | Purpose |
|---|---|---|---|---|
| `developer` | `name` | string | `Your Name` | Displayed as the contractor on invoices |
| `developer` | `email` | string **or list** | `you@example.com` | Author email(s) used to filter commits |
| `finance` | `currency` | string | `USD` | ISO currency code for amounts |
| `finance` | `hourly_rate` | float | `25.0` | Rate per billable hour |
| `algorithm` | `session_gap_hours` | float | `2.0` | Gap that splits one workday into sessions |
| `algorithm` | `first_commit_buffer_mins` | int | `30` | Warm-up added before each session's first commit |
| `reporting` | `company_name` | string | `Freelance Inc.` | Contractor name on the Excel invoice |
| `reporting` | `client_name` | string | `Best Customer LLC` | Client name on the Excel invoice |

## Multiple author emails

If you commit under several addresses (work, personal, old accounts),
`developer.email` accepts a TOML list — matching is case-insensitive:

```toml
[developer]
name = "Jane Doe"
email = ["jane@work.com", "jane.doe@personal.org"]
```

To find every email you commit under in a repo:

```bash
git -C /path/to/repo log --format='%ae' | sort -u
```

## Supported currencies

`USD, EUR, GBP, CHF, CAD, AUD, NZD, JPY, CNY, KRW, INR, BRL, PLN, CZK,
TRY, AED, RUB, UAH, KZT, BYN` — with proper symbols. Any other ISO code
still works and is printed as the code itself (e.g. `SEK25.00`).

> On Windows consoles that cannot encode a symbol (cp1251 etc.),
> Git-Chronos prints the currency code instead — the Excel file is unaffected.

## Validation rules

- `hourly_rate >= 0`
- `session_gap_hours > 0`
- `first_commit_buffer_mins >= 0`
- `developer.email` must be a string or a non-empty list of non-empty strings

`git-chronos status` validates the file and prints the effective settings.
