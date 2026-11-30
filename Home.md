# Git-Chronos Wiki

**Git-Chronos** is a local-first CLI that turns your Git commit history into
billable hours and client-ready reports. It reads commits from your local
repository, reconstructs work sessions, and exports a terminal dashboard,
a styled Excel invoice or a CSV report — completely offline.

- Repository: https://github.com/KokosP/git-chronos
- PyPI: https://pypi.org/project/git-chronos/
- License: MIT — copyright (c) sbgid.com

## Pages

| Page | Contents |
|---|---|
| [[Installation]] | pip, GitHub, and source installs |
| [[Configuration]] | Every key in `~/.git-chronos.toml` |
| [[CLI Reference]] | Commands, flags and examples |
| [[How It Works]] | The session algorithm step by step |
| [[Exports]] | Terminal, Excel and CSV output formats |
| [[Troubleshooting]] | Common errors and fixes |
| [[Contributing]] | How to pick an issue and open a PR |

## Quick start

```bash
pip install git-chronos
git-chronos init          # creates ~/.git-chronos.toml
# edit developer.email in the config to match your Git author email
git-chronos analyze /path/to/repo --export both
```

---

*Enjoying Git-Chronos? A star on the [repository](https://github.com/KokosP/git-chronos) helps other freelancers find it.*
