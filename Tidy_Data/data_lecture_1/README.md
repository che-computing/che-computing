# Tidy Data Part 1: Pandas Fundamentals

**CHEG 667-013 — Chemical Engineering with Computers**  
Department of Chemical and Biomolecular Engineering, University of Delaware

---

## Key idea

Get comfortable loading data into pandas DataFrames, computing descriptive statistics, and making first plots.

## Key goals

- Read CSV files into a `pandas.DataFrame`
- Inspect a dataset with `.head()`, `.info()`, `.describe()`, and `.columns`
- Compute descriptive statistics (mean, median, standard deviation, quantiles)
- Plot histograms and other first-pass figures
- Connect pandas operations to chemical engineering data

---

This is the first hands-on encounter with pandas in the course. We work through two parallel threads: a small textbook example — particulate matter emissions in g/gal across different fuels and vehicle types — and a larger, more playful dataset of Pokemon stats. Both threads cover the same pandas operations applied to different data. The textbook example anchors the methods to a chemical engineering context; the Pokemon dataset is large enough to practice filtering, grouping, and plotting without running out of rows.

For each lesson you will find a **full** version of the notebook (with code and outputs) and a **class** version with code cells blanked for you to fill in during class.


## Setup

All dependencies (`pandas`, `numpy`, `matplotlib`) are installed by `uv sync` from the repository root. See the main course [README](../../README.md) and the [Tidy_Data overview](../README.md).


## Notebooks

| Notebook | Description |
|----------|-------------|
| `ChE w Comp - Data 1.ipynb` | **Full version.** Particulate matter emissions from textbook Tables 1.1 and 1.2 (~138 vehicles). Read CSVs, compute statistics, make first plots. |
| `ChE w Comp - Data 1-Class.ipynb` | **Class version** of the above. Code cells are blanked for in-class work. |
| `pokemon pandas.ipynb` | **Full version.** A wider pandas tour on the Pokemon dataset — selection, filtering, `groupby`, histograms. |
| `pokemon pandas-Class.ipynb` | **Class version** of the above. |
| `orifice.ipynb` | A short standalone example: orifice pressure drop, comparing two correlations. Useful as a numpy/matplotlib refresher rather than a pandas lesson. |


## Data files

| File | Used by | Description |
|------|---------|-------------|
| `table1-1.csv`, `table1-2.csv` | `ChE w Comp - Data 1*.ipynb` | Particulate matter emissions from textbook Tables 1.1 and 1.2 (g/gal, 138 vehicles). |
| `Pokemon.csv` | `pokemon pandas*.ipynb` | Pokemon attributes: HP, Attack, Defense, Type, Generation. |
| `stock_data.csv` | reference dataset | Daily index data, available as an additional dataset to practice on. |
| `carreau fitting example.csv` | reference dataset | Shear-rate / viscosity data for the Carreau model — used in later sections, included here for reference. |


## Where to start

Open `ChE w Comp - Data 1.ipynb` in JupyterLab or VS Code and work through it cell by cell. Once the textbook example feels comfortable, move on to `pokemon pandas.ipynb` and apply the same operations to a larger dataset.
