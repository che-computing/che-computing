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
