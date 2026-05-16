# latex-ci

Reusable GitHub Actions workflow for compiling LaTeX documents (Beamer slides, working-paper drafts, lecture notes) and pushing the rebuilt PDF back to the branch.

## Why

Most of my LaTeX projects share the same CI need: on every push, recompile the main `.tex` and make the up-to-date PDF available without committing it by hand. This repo hosts a single reusable workflow that does that. Each project's `.github/workflows/build.yml` is then a ~10-line caller, so behavior changes propagate by retagging this repo.

This repo is **public** because GitHub requires the host of a reusable workflow to be public when calling repos are private (and most of my project repos are private).

## Usage

In the calling repo, add `.github/workflows/build.yml`:

```yaml
name: Build LaTeX document
on:
  push:
    paths:
      - '<your-tex-dir>/**'
      - '.github/workflows/build.yml'

# Both lines below are REQUIRED. Without contents: write the auto-commit step
# fails silently; without secrets: inherit the reusable workflow cannot use
# GITHUB_TOKEN for its checkout, which surfaces as a startup_failure.
permissions:
  contents: write

jobs:
  build:
    uses: daisukeadachi/latex-ci/.github/workflows/build-latex.yml@v1
    with:
      working-directory: <your-tex-dir>
      main-file: main                 # without .tex
      engine: xelatex                 # or pdflatex, lualatex
      run-bibtex: 'true'              # set to 'false' to skip
      placeholder-grep: ''            # optional, see below
      auto-commit: 'true'             # set to 'false' for artifact-only builds
    secrets: inherit
```

Pin to a tag (`@v1`) so behavior is reproducible. `@main` works during early iteration but exposes you to upstream changes.

### Inputs

| Input | Default | Notes |
|---|---|---|
| `working-directory` | `.` | Directory containing the main `.tex` file |
| `main-file` | `main` | Basename without extension. CI compiles `<main-file>.tex` |
| `engine` | `xelatex` | `xelatex`, `pdflatex`, or `lualatex` |
| `run-bibtex` | `'true'` | Run a bibliography tool between passes. The tool is selected by `bib-engine` |
| `bib-engine` | `'bibtex'` | `bibtex` (for natbib/BibTeX) or `biber` (for biblatex). Has no effect when `run-bibtex` is `'false'` |
| `placeholder-grep` | `''` | Extended-regex pattern. If matched in `<main-file>.log`, the auto-commit step is skipped. See below |
| `auto-commit` | `'true'` | Commit the rebuilt PDF back to the branch with a `[skip ci]` message. The workflow always uploads the PDF as an artifact regardless of this setting |
| `texlive-packages` | `''` | Space-separated apt packages to install on top of the base set (texlive-xetex/luatex, recommended/extra fonts, latex-extra, bibtex-extra, publishers, science) |
| `artifact-name` | `built-pdf` | Prefix for the uploaded artifact. The ref name and SHA are appended |
| `artifact-retention-days` | `30` | 1-90 |

### Placeholder-grep -- why it exists

Some projects' `.tex` files `\input{}` auto-generated macros from a **sibling repo** that is not checked out in CI. Those projects use `\IfFileExists` to fall back to literal `?` cells when the sibling repo is absent. The CI build then still succeeds, but the PDF has placeholder cells.

If you committed a locally rendered PDF with real numbers and CI then auto-commits a placeholder version on top of it, that is a regression. The `placeholder-grep` input lets you nominate a regex (typically a `\message{}` string from the `\IfFileExists` else branch) that, when found in the log, signals "this build is incomplete; skip the auto-commit but still upload the artifact for QA."

Example for the `cefau_retreat_2026` slide deck:

```yaml
    with:
      working-directory: slides
      placeholder-grep: '(macros_recommended_iv\.tex|macros_gravity_step2B_noint\.tex) not found'
```

Projects without an `\IfFileExists` fallback can leave `placeholder-grep` empty and the check is skipped.

## Versioning

- `v1` -- current stable interface
- `main` -- bleeding edge

Callers should pin to a tag.

## Limitations

- Only single-main-file projects. Multi-document repos need either multiple caller workflows or a wrapping job matrix
- Linux runners only (Ubuntu latest)
- The base TeX Live install is ~1 GB and takes ~2-3 minutes to pull, so each CI run is in the 3-5 minute range. Caching the TeX Live install can shave this down further but is not implemented yet
- Cross-repo macros / figures: see the `placeholder-grep` discussion. For a fully self-contained CI build, vendor or commit the dependencies in the calling repo
