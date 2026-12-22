# 0001. Publish a static site on GitHub Pages

- **Status:** Accepted, recorded retrospectively
- **Decided:** February 2026
- **Reasoning:** Free hosting is documented in the README; the rest is inferred

## Context

Musicians should be able to copy the template and get a working site without paying for hosting or installing anything.

## Decision

Everything the site needs lives in `public/`. One workflow, `deploy-site.yml`, runs on each push to `main`. It compiles the media, copies `repertoire.abc` into `public/`, writes directory index pages, and deploys the folder to GitHub Pages. There is no framework or build tool. `scripts/generate_indexes.py` uses only the Python standard library, because Pages does not list directories itself.

## Consequences

- A new tunebook needs only a GitHub account and Pages enabled with GitHub Actions as its source.
- The site is rebuilt in one place, with nothing to run locally.
- Index pages and the copied `.abc` file are made during deployment and are not committed.
- Everything in `public/` is published, including the intermediate `.ps` files beside each PDF.
