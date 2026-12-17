# UNF Montreal — English website

English version of the UNF Montreal website, translated from [UNFmontreal/fr](https://github.com/UNFmontreal/fr).

Deployed at: https://unfmontreal.github.io/en/

## Development

```bash
pip install jupyter-book
myst start
```

## Keeping English and French in step

There is no automatic translation sync. Every change to the site is made in both repos, as two pull requests with the same branch name that link to each other, and checked with the `/verify` Claude Code skill (`.claude/skills/verify/`). See `CLAUDE.md` for the rules.

The flag links (🇫🇷 / 🇬🇧) on each page point to the equivalent page in the other language — the path is preserved, so `/en/facility/access` links to `/fr/facility/access` and vice versa.
