# Tidy Data

**CHEG 667-013 -- Chemical Engineering with Computers**  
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
| [data_lecture_1](data_lecture_1/) | **Pandas fundamentals** | Reading CSV files, descriptive statistics, histograms, and basic plotting. Datasets: stock indices, Pokemon stats, PM emissions. |
| [data_lecture_2](data_lecture_2/) | **Tidy data and visualization** | Wide vs. long format, `melt()`, regular expressions, reading Excel files. Introduction to Seaborn for publication-quality plots. |
| [data_lecture_3](data_lecture_3/) | **Advanced pandas and VLE** | `apply()` and lambda functions, merging DataFrames, Seaborn styling. Application: vapor-liquid equilibrium with the Antoine equation. |

## Notebooks

Notebooks marked **(student)** are the versions distributed for class and **do not contain solutions**. The matching file without the marker is the complete version.

### data_lecture_1 — Pandas fundamentals

| Notebook | Description |
|----------|-------------|
| [ChE w Comp - Data 1.ipynb](data_lecture_1/ChE%20w%20Comp%20-%20Data%201.ipynb) | Core pandas workflow: read a text file into a DataFrame, loop over columns, compute descriptive statistics, and plot. Uses `stock_data.csv` and the `table1-*.csv` files. |
| [ChE w Comp - Data 1-Class.ipynb](data_lecture_1/ChE%20w%20Comp%20-%20Data%201-Class.ipynb) | **(student)** No solutions. |
| [pokemon pandas.ipynb](data_lecture_1/pokemon%20pandas.ipynb) | Extended pandas introduction on `pokemon.csv`: filtering, `describe()`, and Seaborn distribution plots (`displot`, `boxplot`, `countplot`). |
| [pokemon pandas-Class.ipynb](data_lecture_1/pokemon%20pandas-Class.ipynb) | **(student)** No solutions; shorter than the full notebook. |
| [pokemon_pandas_class.ipynb](data_lecture_1/pokemon_pandas_class.ipynb) | **(student)** Near-duplicate of `pokemon pandas.ipynb` under a different naming convention — see note below. |
| [orifice.ipynb](data_lecture_1/orifice.ipynb) | Orifice pressure drop: pressure recovery to the vena contracta versus total permanent loss. NumPy and matplotlib only, no pandas. |

### data_lecture_2 — Tidy data, regex, and Seaborn

| Notebook | Description |
|----------|-------------|
| [1st_tidy_data_example.ipynb](data_lecture_2/1st_tidy_data_example.ipynb) | The tidy data principles: several ways to build a DataFrame, basic cleaning, and the wide-versus-long distinction via `melt()` and `wide_to_long()`. Start here. |
| [wide_v_long_example.ipynb](data_lecture_2/wide_v_long_example.ipynb) | Focused round trip on a small synthetic table: wide → long with `wide_to_long`, plot with `hue` and faceting, then back to wide with `pivot`. |
| [2nd_item_explore_my_lab_data.ipynb](data_lecture_2/2nd_item_explore_my_lab_data.ipynb) | Applies reshaping to real experimental data (`my_lab_data.csv`) — `melt`, `pivot`, and Seaborn scatter plots. |
| [regex.ipynb](data_lecture_2/regex.ipynb) | Regular expressions in Python: `re.search`, `re.findall`, and pattern syntax for pulling structure out of messy text. |
| [3rd_item_Domestic names.ipynb](data_lecture_2/3rd_item_Domestic%20names.ipynb) | Regex applied to the USGS Domestic Names dataset — parsing and filtering pipe-delimited geographic name files. |
| [FL names.ipynb](data_lecture_2/FL%20names.ipynb) | Short worked example on the Florida subset of the USGS names data. |
| [VA names.ipynb](data_lecture_2/VA%20names.ipynb) | Short worked example on the Virginia subset. |
| [seaborn_intro_s25.ipynb](data_lecture_2/seaborn_intro_s25.ipynb) | Spring 2025 Seaborn tour: reading multi-sheet Excel, then `histplot`, `kdeplot`, `jointplot`, `lmplot`, `catplot`, and figure styling. Superseded by the S26 version in `data_lecture_3`. |

### data_lecture_3 — Functions, merging, and VLE

| Notebook | Description |
|----------|-------------|
| [pandas_functions_s26.ipynb](data_lecture_3/pandas_functions_s26.ipynb) | Building new columns with `apply`, lambda functions, and string methods; combining tables with `merge` and `concat`. |
| [class_pandas_functions_s26.ipynb](data_lecture_3/class_pandas_functions_s26.ipynb) | **(student)** No solutions. |
| [seaborn_intro_s26.ipynb](data_lecture_3/seaborn_intro_s26.ipynb) | Current Seaborn tour: multi-sheet Excel import, distribution and regression plots, `pairplot`, and theme/style control. |
| [class_seaborn_intro_s26.ipynb](data_lecture_3/class_seaborn_intro_s26.ipynb) | **(student)** No solutions. |
| [VLE_1_start.ipynb](data_lecture_3/VLE_1_start.ipynb) | Starter skeleton for the vapor-liquid equilibrium exercise — Antoine equation and `scipy.optimize`, to be completed as homework. |

> **Note on naming.** Student copies use three different conventions across this folder: a `-Class` suffix (`data_lecture_1`), a `class_` prefix (`data_lecture_3`), and `pokemon_pandas_class.ipynb`. Settling on one convention would make them easier to find.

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
