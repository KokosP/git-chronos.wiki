# How It Works

Git-Chronos reconstructs billable time from the only timestamp your work
already has: the commit log.

## Pipeline

```
git log  →  author filter  →  date filter  →  group by day
        →  split sessions  →  add warm-up buffer  →  sum & bill
```

1. **Collect.** Commits are read via GitPython. With `--all`, every ref is
   traversed and commits are deduplicated by SHA (`refs/stash` is skipped).
   Without `--all`, only the `HEAD` history is used.

2. **Filter.** Only commits whose author email matches `developer.email`
   (case-insensitive; a list of addresses is allowed). The `--since`/`--until`
   period is applied on the commit date.

3. **Group by day.** Commits are sorted chronologically and bucketed per
   calendar day — nobody bills across midnight as one block.

4. **Split into sessions.** Within a day, if the gap between two consecutive
   commits exceeds `session_gap_hours` (default **2 h**), a new session
   starts. The idle gap itself is **never billed**. A gap of exactly
   `session_gap_hours` still counts as one session.

5. **Warm-up buffer.** `first_commit_buffer_mins` (default **30**) is added
   before the first commit of every session — real work starts before the
   first `git commit`. So `session_minutes = last_commit − first_commit + buffer`.

6. **Task attribution.** If a commit subject starts with a prefix like
   `TASK-123:` or `feature:`, the session inherits the first prefix found
   in it. Hours are aggregated per task for the breakdown; sessions without
   a prefix fall under `General`.

7. **Bill.** `total_amount = total_hours × hourly_rate`, rendered in the
   configured currency.

## Worked example

```
09:00  feat: scaffold API
09:30  feat: add routes
13:00  fix: typo in handler        ← gap 3.5 h > 2 h → new session
```

- Session 1: 09:00–09:30 + 30 min buffer → **1.0 h**
- Session 2: 13:00 + 30 min buffer → **0.5 h**
- Total **1.5 h** at `$40/h` → **$60.00**, all attributed to task `feat`.

## What is deliberately not billed

- Time between sessions (lunch, evenings, weekends)
- Days without commits
- Time after the last commit of a session
