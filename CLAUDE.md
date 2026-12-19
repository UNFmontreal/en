# UNF Montréal — English site (MyST/Jupyter Book v2)

## Project context

English mirror of the UNF Montréal website, built with MyST markdown and Jupyter Book v2. The French site is the reference for content; this site translates it.

- **This repo:** https://github.com/UNFmontreal/en
- **French site (reference):** https://github.com/UNFmontreal/fr, served at https://unf-montreal.ca; local clone expected at `../fr`

## Stack

- [Jupyter Book v2](https://jupyterbook.org) (powered by [mystmd](https://mystmd.org))
- Site config and TOC: `myst.yml` — same files, order and nesting as the French `myst.yml`; only titles are translated
- Deployed via GitHub Actions (`.github/workflows/deploy.yml`) to GitHub Pages at `https://unfmontreal.github.io/en/`
- GitHub Pages source must be set to **GitHub Actions**
- The 🇫🇷 FR button on each page links to the same page on the French site (rewritten at build time by the deploy workflow)

## Structure

```
myst.yml                  # site config + full TOC
intro.md                  # landing page
team.md                   # team gallery (grid layout)
contact.md
about.md                  # history of the UNF
links.md                  # useful links
facility/                 # access, MRI, simulation and testing rooms, hardware/software, neurothèque
your_study/               # before the visit, MRI setup, visit, emergencies, after the visit
your_data/                # data storage, download, preprocessing, analysis
documents/                # screening forms (+ PDFs), logos, rates
images/                   # logo, team photos and documentation images
custom.css
.claude/skills/verify/    # /verify skill: checks fr and en match (identical in both repos)
.github/workflows/        # GitHub Actions deploy workflow, and verify.yml (fr/en check, identical in both repos)
```

## Bilingual site — mandatory rules

The site exists in French (`UNFmontreal/fr`, the reference for content) and English (this repo). The two must always say the same thing. There is no automatic sync: keeping them in step is part of every change.

### Companion pull request

Any pull request that changes the site — `*.md` pages, `myst.yml`, `images/`, `documents/`, `custom.css` — must have a matching pull request on `UNFmontreal/fr` carrying the French version of the same change.

- Use the same branch name in both repos, and link each pull request from the other's description.
- When revising a pull request, **amend its companion pull request** (push to the same branch in the other repo) instead of opening a new one. Open a companion pull request only if none exists.
- Use the local clone at `../fr`; if it is missing, `gh repo clone UNFmontreal/fr ../fr`. Start from an up-to-date `main`.
- A content change normally starts in French. If it starts here, write the French version too, and keep wording faithful in both directions.
- Translate human-readable text only (headings, paragraphs, table cells, link text, card titles, alt text, frontmatter `title`/`description`). Keep MyST directives, frontmatter keys, links, URLs, emails, image and file paths, markdown formatting and inline HTML exactly as they are. Copy new or changed files in `images/` and `documents/` byte for byte.
- Copy phone numbers character for character, with the same spaces and dashes. The `/verify` number check reads a space as a thousands separator (as in `1 500 $`), so `514 340 3540` on one side and `514-340-3540` on the other is reported as a mismatch.
- Changes to repo plumbing (CI, `README.md`, `CLAUDE.md`, `.claude/`) need a companion pull request only when the same change applies to `fr`. The `.claude/skills/verify/` files and `.github/workflows/verify.yml` must stay identical in both repos.

### Mandatory `/verify`

Run `/verify` (`.claude/skills/verify/SKILL.md`) with both branches checked out:

- before opening a pull request that changes the site,
- after every later revision to it (in either repo),
- and before saying it is ready.

The `Verify fr/en match` GitHub Action runs the structural check of `/verify` (`compare_sites.py`) on every pull request, against the companion branch, so it also catches changes made outside Claude Code (e.g. in GitHub's web editor). It must pass, but it does not replace `/verify`: the content review still has to be done by reading.

A pull request is not ready while `/verify` or the Action fails. Put the `/verify` report in both pull request descriptions and keep it current.

## Build locally

```bash
pip install jupyter-book
jupyter-book build --html
```

Output is in `_build/html/`.
