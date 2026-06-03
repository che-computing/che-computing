# Handoff: `tidy-data-readmes` branch

> **Temporary file — delete before merging to `main`.**
> This document is a prompt-style handoff so the next contributor (human or Claude) can pick up the work mid-stream.

---

## The task

Continue building out per-subsection `README.md` files across `Tidy_Data/` and `Scientific_Computing_Stack/`, mirroring the pattern already established in `LLMs/<NN-section>/README.md` and now prototyped in `Tidy_Data/data_lecture_1/README.md` (commit on this branch).

**Scope of this branch is structure + markdown only.** Do **not**:

- Add Colab badges or "Open in Colab" links yet (deferred — see below).
- Rename folders or notebooks (e.g. typo `Nonlinear_algrbebraic_equations`, spaces in `PDEs and FD`, stray paren in `DiffEq)Lecture_4_BVPs`). These are real issues but renaming would break student bookmarks; defer to a separate discussion.
- Delete the apparent-duplicate notebooks (e.g. three pokemon notebooks in `Tidy_Data/data_lecture_1/`). The README can stay quiet about non-canonical files for now.

---

## Pattern to mirror

The canonical example for **top-level section** READMEs is `LLMs/README.md`. `Tidy_Data/README.md` and `Scientific_Computing_Stack/README.md` already follow it. Don't touch those.

The canonical example for **subsection** READMEs is `LLMs/02-ollama/README.md` (or `LLMs/06-neural-networks/README.md` for a notebook-heavier subsection). On this branch, `Tidy_Data/data_lecture_1/README.md` is the prototype — match its shape:

1. Title block: `# <Section> Part N: <Topic>` + bold course banner (CHEG 667-013, department line).
2. `---`
3. `## Key idea` — one sentence.
4. `## Key goals` — 3–6 bullets, action verbs.
5. `---`
6. Narrative paragraph(s) — explain *why* the section exists and *what* it covers.
7. `## Setup` — short, point to `uv sync` and the parent READMEs.
8. `## Notebooks` — table: filename | description. Distinguish **full** vs **class** versions where applicable.
9. `## Data files` — table: filename | used by | description.
10. `## Where to start` — one-paragraph entry point.

Be honest. If two notebooks are clearly a full/class pair, say so. If a file's purpose isn't clear from inspection, mark it "reference dataset" or omit it rather than inventing a use.

---

## Remaining work, in priority order

### 1. `Tidy_Data/data_lecture_2/README.md`

Folder contains: `1st_tidy_data_example.ipynb`, `2nd_item_explore_my_lab_data.ipynb`, `3rd_item_Domestic names.ipynb`, `FL names.ipynb`, `VA names.ipynb`, `regex.ipynb`, `seaborn_intro_s25.ipynb`, `wide_v_long_example.ipynb`, plus `DomesticNames_DE.txt`, `DomesticNames_FL.txt`, `DomesticNames_VA.txt`, `data_in_excel.xlsx`, `data_in_excel_exercise.xlsx`, `my_lab_data.csv`.

Topic from `Tidy_Data/README.md`: *"Tidy data and visualization — wide vs. long format, `melt()`, regular expressions, reading Excel files. Introduction to Seaborn."*

### 2. `Tidy_Data/data_lecture_3/README.md`

Folder contains: `VLE_1_start.ipynb`, `class_pandas_functions_s26.ipynb`, `class_seaborn_intro_s26.ipynb`, `pandas_functions_s26.ipynb`, `seaborn_intro_s26.ipynb`, plus `data_in_excel.xlsx`, `exercise_data_in_excel.xlsx`.

Topic: *"Advanced pandas and VLE — `apply()` and lambda functions, merging DataFrames, Seaborn styling. Application: VLE with the Antoine equation."*

The `class_*` vs non-`class_*` pairing is the same full/class convention.

### 3. `Scientific_Computing_Stack/<subsection>/README.md` × 6

This is the largest section. One subsection-level README per:

- `Nonlinear_algrbebraic_equations/` (note: folder name is misspelled; do NOT rename in this branch)
- `Numerical_integration/`
- `Curve_fitting/`
- `Non_parametric_models/`
- `DiffEq/`
- `PDEs and FD/`

Several of these have **sub-subsections** (e.g. `Nonlinear_algrbebraic_equations/scientific_computing_lecture_1/` through `_4/`). The right call is probably one README at the `Nonlinear_algrbebraic_equations/` level that links to and summarizes each `lecture_N/` folder, rather than four nested READMEs. Confirm with Eric before writing if unsure.

### 4. Then stop and ask

Once all subsection READMEs exist, this branch is done. Open a PR against `main`. **Delete this `HANDOFF.md` file** as part of the same PR.

---

## Deferred — for a later branch, not this one

### Colab integration

The eventual plan: add **"Open in Colab"** badges so students can open any notebook in Google Colab with one click. The badge form is:

```markdown
[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/che-computing/che-computing/blob/main/<path/to/notebook.ipynb>)
```

Open decisions when this work begins:

- One badge per notebook in the table, or a single "Open this section in Colab" link per README?
- Branch target: `main` (stable) vs a development branch (lets us preview before merge). Probably `main`.
- Many notebooks reference local data files (`pd.read_csv('Pokemon.csv')`). For Colab they need either an inline-data setup cell at the top or a `wget` pulling the CSV from the GitHub raw URL. This is per-notebook work, not just README work.
- One Colab-ready notebook already exists as a precedent: `LLMs/06-neural-networks/nn_workshop_colab.ipynb` (commit `cc4ded0`). It uses inline data.

### Folder / file renaming

Defer to a separate, deliberate pass. Candidates noted:

- `Scientific_Computing_Stack/Nonlinear_algrbebraic_equations/` → `Nonlinear_algebraic_equations/` (typo).
- `Scientific_Computing_Stack/PDEs and FD/` → `PDEs_and_FD/` (spaces force `%20` in URLs and READMEs).
- `Scientific_Computing_Stack/DiffEq/DiffEq)Lecture_4_BVPs/` → `DiffEq_Lecture_4_BVPs/` (stray paren).
- `Tidy_Data/data_lecture_1/Untitled.ipynb` (0 cells), `lecture 4.zip`, `pokemon_old.csv`, and the third pokemon notebook `pokemon_pandas_class.ipynb` (duplicate of `pokemon pandas-Class.ipynb`?) — candidates for cleanup.

Risk: renames break any in-progress student clones or syllabus links.

---

## Working tree notes

When this handoff was written, the working tree on `tidy-data-readmes` carried these uncommitted pre-existing changes (unrelated to the prototype):

- `LLMs/06-neural-networks/nn_noisy_workshop.ipynb` and `nn_workshop.ipynb` — modified (likely run outputs).
- Untracked: `LLMs/02-ollama/arxiv_cl.xml`, `LLMs/03-rag/data_arxiv/`.

These are not part of the prototype. Decide whether to commit, discard, or stash before staging your README work.

## Branch context

- `main` is the active development branch (per updated `CLAUDE.md` on this branch).
- `wills_cleaning` was already merged into `main` (zero divergence) at the time this branch was cut. Safe to delete on GitHub.
- `initial-build-out` is archived (4 months stale). Do not commit there.
- This branch (`tidy-data-readmes`) was cut from `main @ cc4ded0`.
