# Tidy Data

**CHEG 667-013 — Chemical Engineering with Computers**  
Department of Chemical and Biomolecular Engineering, University of Delaware

---

## Key idea

Work with real data using pandas: load it, clean it, reshape it, and visualize it.

## Key goals

- Read data from CSV and Excel files into pandas DataFrames
- Compute descriptive statistics and explore datasets
- Understand tidy data principles and convert between wide and long formats
- Use regular expressions for text processing
- Visualize data with Seaborn and Matplotlib
- Apply these tools to chemical engineering problems (VLE, experiment analysis)

---

## Sections

| Folder | Topic | Description |
|--------|-------|-------------|
| [data-lecture-1](data-lecture-1/) | **Pandas fundamentals** | Reading CSV files, descriptive statistics, histograms, and basic plotting. Datasets: stock indices, Pokemon stats, PM emissions. |
| [data-lecture-2](data-lecture-2/) | **Tidy data and visualization** | Wide vs. long format, `melt()`, regular expressions, reading Excel files. Introduction to Seaborn for publication-quality plots. |
| [data-lecture-3](data-lecture-3/) | **Advanced pandas and VLE** | `apply()` and lambda functions, merging DataFrames, Seaborn styling. Application: vapor-liquid equilibrium with the Antoine equation. |

## Notebooks

Notebooks marked **(student)** are the versions distributed for class and **do not contain solutions**. The matching file without the marker is the complete version.

### data-lecture-1 — Pandas fundamentals

- **[`che-w-comp-data-1.ipynb`](data-lecture-1/che-w-comp-data-1.ipynb)** — Core pandas workflow: read a text file into a DataFrame, loop over columns, compute descriptive statistics, and plot. Uses `stock-data.csv` and the `table1-*.csv` files.
- **[`che-w-comp-data-1-class.ipynb`](data-lecture-1/che-w-comp-data-1-class.ipynb)** *(student)* — No solutions.
- **[`pokemon-pandas.ipynb`](data-lecture-1/pokemon-pandas.ipynb)** — Extended pandas introduction on `pokemon.csv`: filtering, `describe()`, and Seaborn distribution plots (`displot`, `boxplot`, `countplot`).
- **[`pokemon-pandas-class.ipynb`](data-lecture-1/pokemon-pandas-class.ipynb)** *(student)* — No solutions; shorter than the full notebook.
- **[`pokemon-pandas-class-v2.ipynb`](data-lecture-1/pokemon-pandas-class-v2.ipynb)** *(student)* — Near-duplicate of `pokemon-pandas.ipynb` under a different naming convention — see note below.
- **[`orifice.ipynb`](data-lecture-1/orifice.ipynb)** — Orifice pressure drop: pressure recovery to the vena contracta versus total permanent loss. NumPy and matplotlib only, no pandas.

### data-lecture-2 — Tidy data, regex, and Seaborn

- **[`1st-tidy-data-example.ipynb`](data-lecture-2/1st-tidy-data-example.ipynb)** — The tidy data principles: several ways to build a DataFrame, basic cleaning, and the wide-versus-long distinction via `melt()` and `wide_to_long()`. Start here.
- **[`wide-v-long-example.ipynb`](data-lecture-2/wide-v-long-example.ipynb)** — Focused round trip on a small synthetic table: wide → long with `wide_to_long`, plot with `hue` and faceting, then back to wide with `pivot`.
- **[`2nd-item-explore-my-lab-data.ipynb`](data-lecture-2/2nd-item-explore-my-lab-data.ipynb)** — Applies reshaping to real experimental data (`my-lab-data.csv`) — `melt`, `pivot`, and Seaborn scatter plots.
- **[`regex.ipynb`](data-lecture-2/regex.ipynb)** — Regular expressions in Python: `re.search`, `re.findall`, and pattern syntax for pulling structure out of messy text.
- **[`3rd-item-domestic-names.ipynb`](data-lecture-2/3rd-item-domestic-names.ipynb)** — Regex applied to the USGS Domestic Names dataset — parsing and filtering pipe-delimited geographic name files.
- **[`fl-names.ipynb`](data-lecture-2/fl-names.ipynb)** — Short worked example on the Florida subset of the USGS names data.
- **[`va-names.ipynb`](data-lecture-2/va-names.ipynb)** — Short worked example on the Virginia subset.
- **[`seaborn-intro-s25.ipynb`](data-lecture-2/seaborn-intro-s25.ipynb)** — Spring 2025 Seaborn tour: reading multi-sheet Excel, then `histplot`, `kdeplot`, `jointplot`, `lmplot`, `catplot`, and figure styling. Superseded by the S26 version in `data-lecture-3`.

### data-lecture-3 — Functions, merging, and VLE

- **[`pandas-functions-s26.ipynb`](data-lecture-3/pandas-functions-s26.ipynb)** — Building new columns with `apply`, lambda functions, and string methods; combining tables with `merge` and `concat`.
- **[`class-pandas-functions-s26.ipynb`](data-lecture-3/class-pandas-functions-s26.ipynb)** *(student)* — No solutions.
- **[`seaborn-intro-s26.ipynb`](data-lecture-3/seaborn-intro-s26.ipynb)** — Current Seaborn tour: multi-sheet Excel import, distribution and regression plots, `pairplot`, and theme/style control.
- **[`class-seaborn-intro-s26.ipynb`](data-lecture-3/class-seaborn-intro-s26.ipynb)** *(student)* — No solutions.
- **[`vle-1-start.ipynb`](data-lecture-3/vle-1-start.ipynb)** — Starter skeleton for the vapor-liquid equilibrium exercise — Antoine equation and `scipy.optimize`, to be completed as homework.

**Note on naming.** Student copies use three different conventions across this folder: a `-Class` suffix (`data-lecture-1`), a `class_` prefix (`data-lecture-3`), and `pokemon-pandas-class-v2.ipynb`. Settling on one convention would make them easier to find.

---

## Key libraries

| Library | Used for |
|---------|----------|
| `pandas` | DataFrames, data loading, reshaping, grouping |
| `seaborn` | Statistical visualization (histograms, KDE, box plots, pair plots) |
| `matplotlib` | General plotting |
| `numpy` | Numerical operations |
| `re` | Regular expressions for text and string processing |

## What is tidy data?

A dataset is *tidy* when:

1. Each variable is a column
2. Each observation is a row
3. Each type of observational unit is a table

Most of the effort in real data analysis is getting data into this form. Once it is tidy, pandas and Seaborn make analysis and visualization straightforward.
