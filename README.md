# Student Performance — EDA

Exploratory Data Analysis (EDA) of a student‑performance dataset using a single, reproducible Jupyter notebook. The analysis focuses on data quality, distributions, and simple segment comparisons for the **Class** label (`L`, `M`, `H`) across several student/parent attributes.

> Notebook: `main.ipynb` · Language: Python 3 · Libraries: pandas, plotly.express

---

## Table of Contents
- [Overview](#overview)
- [Dataset](#dataset)
- [Notebook Guide](#notebook-guide)
- [Quickstart](#quickstart)
- [Visualizations Produced](#visualizations-produced)
- [Project Structure](#project-structure)
- [Requirements](#requirements)
- [Reproducibility Notes](#reproducibility-notes)
- [License & Data Usage](#license--data-usage)
- [Acknowledgments](#acknowledgments)

---

## Overview

This repository contains a compact EDA of a student outcomes dataset. It:
- Loads the dataset into a pandas DataFrame.
- Checks basic data quality (shape, dtypes, nulls via `df.head()` and `df.info()`).
- Computes a **correlation heatmap** over numeric features.
- Explores how the **Class** label (`L` → Low, `M` → Medium, `H` → High) distributes across:
  - **Relation** (parent/guardian relation)
  - **Semester**
  - **ParentschoolSatisfaction**
  - **StudentAbsenceDays**

All charts are interactive and created with **Plotly Express**.

---

## Dataset

- **Expected filename:** `xAPI-Edu-Data__parsed_from_ARFF_.csv`  
- **Recommended location:** `./data/xAPI-Edu-Data__parsed_from_ARFF_.csv`

> If your notebook currently references a local Windows path, change it to a **relative** path for portability, e.g.:
```python
import pandas as pd
df = pd.read_csv("./data/xAPI-Edu-Data__parsed_from_ARFF_.csv")
```

**Key columns used in the notebook**
- `Class` (categorical: `L`, `M`, `H`)
- `Relation`
- `Semester`
- `ParentschoolSatisfaction`
- `StudentAbsenceDays`
- Numeric columns present in the dataset (used in the correlation heatmap)

---

## Notebook Guide

The notebook `main.ipynb` is organized as follows:

1. **Imports & Data Load**  
   ```python
   import pandas as pd
   import plotly.express as px
   df = pd.read_csv("./data/xAPI-Edu-Data__parsed_from_ARFF_.csv")
   ```

2. **Quick Peek**  
   `df.head()` and `df.info()`

3. **Correlation Analysis**  
   ```python
   px.imshow(df.select_dtypes('number').corr(), text_auto=True, title='Correlation')
   ```

4. **Distributions & Facets**
   - Class distribution by **Relation**  
     ```python
     px.histogram(df, x='Class', facet_col='Relation', color='Class',
                  category_orders={'Class': ['L', 'M', 'H']},
                  title='Class Distribution By Parent')
     ```
   - Class distribution by **Semester**  
     ```python
     px.histogram(df, x='Class', facet_col='Semester', color='Class',
                  category_orders={'Class': ['L', 'M', 'H']},
                  title='Distribution Of Classes Based On Semester')
     ```
   - Class distribution by **ParentschoolSatisfaction**  
     ```python
     px.histogram(df, x='Class', facet_col='ParentschoolSatisfaction', color='Class',
                  category_orders={'Class': ['L', 'M', 'H']},
                  title='Class Distribution by Parent School Satisfaction')
     ```
   - **StudentAbsenceDays** vs Class  
     ```python
     px.histogram(df, x='StudentAbsenceDays', facet_col='Class', color='StudentAbsenceDays',
                  category_orders={'Class': ['L', 'M', 'H']},
                  title='Distribution of High-Level Students by Absence Days')
     ```

> Tip: In Plotly charts, use the camera icon to export images (PNG/SVG).

---

## Quickstart

```bash
# 1) Clone
git clone <your-repo-url>
cd <your-repo-folder>

# 2) (Optional) Create a virtual environment
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate

# 3) Install requirements
pip install -r requirements.txt

# 4) Add data
mkdir -p data
# Place xAPI-Edu-Data__parsed_from_ARFF_.csv at ./data/

# 5) Launch Jupyter
jupyter lab   # or: jupyter notebook
# Open main.ipynb and Run All
```

---

## Visualizations Produced

- **Correlation Heatmap** — numeric feature correlations.
- **Class × Relation** — faceted histogram.
- **Class × Semester** — faceted histogram.
- **Class × ParentschoolSatisfaction** — faceted histogram.
- **StudentAbsenceDays × Class** — faceted histogram.

---

## Project Structure

```
.
├─ main.ipynb
├─ data/
│  └─ xAPI-Edu-Data__parsed_from_ARFF_.csv   # (not tracked; see .gitignore)
├─ requirements.txt
└─ README.md
```

Recommended `.gitignore` additions:
```
data/*
!data/.gitkeep
.ipynb_checkpoints/
```

---

## Requirements

Create a `requirements.txt` like:

```
pandas>=2.0
plotly>=5.0
jupyterlab>=4.0
```

Install with:
```bash
pip install -r requirements.txt
```

---

## Reproducibility Notes

- Use **relative paths** for data files (see example above).  
- Keep class ordering consistent: `['L', 'M', 'H']`.  
- If your dataset schema changes, update facet column names to match the new headers.

---

## License & Data Usage

Use this EDA for educational/research purposes. Ensure you have the right to use and share the dataset (check the dataset’s original license/terms).

---

## Acknowledgments

Thanks to the authors of pandas and Plotly, and to the original dataset providers.
