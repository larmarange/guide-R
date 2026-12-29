# AGENTS.md

## What this repo is

- Quarto **book** project (`_quarto.yml`: `type: book`, `lang: fr`): « Guide pour l'analyse de données d'enquêtes avec R » (Joseph Larmarange). Sources are `.qmd` files; there is no R package code, no tests, no CI, no linter.
- Top-level directories are the book's parts: `bases/`, `manipulation/`, `analyses/`, `donnees_ponderees/`, `manipulation_avancee/`, `analyses_avancees/`, `extra/`.
- The chapter list, order, and parts are defined in `_quarto.yml`. A new `.qmd` file must be registered there, otherwise it is not part of the book.
- Companion CRAN package `{guideR}` is used in examples and always called with the `guideR::` prefix. Datasets mostly come from R packages (e.g. `gtsummary::trial`); there is no local data directory.
- R code (including the chunks inside `.qmd` files) follows the tidyverse style guide (<https://style.tidyverse.org/>) as much as possible.

## Building

- Build the whole book: `quarto render` → site written to `docs/` (`output-dir` in `_quarto.yml`). A full render takes several minutes. `quarto` (1.12.2) and `R` are available in this environment.
- Do not try `quarto render <chapter>.qmd` to render one chapter quickly: with Quarto 1.12.2 it triggers a full-book render (~55 targets) anyway, and it wiped the committed `docs/` tree during the run.
- `execute: freeze: auto` caches executed results in `_freeze/` (gitignored); unchanged chapters are not re-executed. `index.qmd` sets `freeze: false`.
- PDF/EPUB outputs use the **typst** engine (configured under `format:` in `_quarto.yml`), not LaTeX.
- R dependencies: no lockfile. `Rscript packages_update.R` installs/updates every package found via `renv::dependencies()`.

## `docs/` is committed rendered output — handle with care

- `docs/` contains the rendered site (HTML, figures under `*_files/`, `guide-R.pdf`, `guide-R.epub`) and **is committed to git**; it is published as-is via GitHub Pages (https://larmarange.github.io/guide-R/).
- Never hand-edit anything under `docs/`. After editing chapters, re-render with `quarto render`, then check `git status`: an interrupted or failed render can leave `docs/` partially deleted and stray `.html` files next to the sources.
- To undo a bad render: `git restore docs/ && git clean -fd -e AGENTS.md` (never `git clean` without the exclusion — it would delete uncommitted work).
- Commit history is mostly « rebuild » commits (small diffs against `docs/`); rendering is manual, local only (no CI deploys).

## French writing conventions (French is the working language)

- All prose is in French. Match the tone and style of the surrounding chapters.
- Apostrophes: write a straight `'` in source; Pandoc's smart typography renders the typographic `’`.
- French guillemets: prefer `<q>…</q>` (rendered as `« … »` because `lang: fr`); literal `« … »` also occurs in older chapters.
- Non-breaking spaces (U+00A0, typed literally in source) are expected inside French guillemets and before `;`, `!`, `?` (existing chapters also use them before `:`).
- Internal cross-references use section labels: targets are labelled `{#sec-…}` (e.g. `{#sec-contrastes}`) and referenced as `@sec-…`.

## Workflow rules

- **Never commit on your own.** All changes must be reviewed by a human first. Leave changes in the working tree and summarize what was changed for review.
