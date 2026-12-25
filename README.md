# 🐼 Pandas Practice & Data Analysis Mastery

A comprehensive collection of **141 hands-on Jupyter Notebook questions** designed to build and demonstrate end-to-end mastery of **Pandas** and **Data Analysis** in Python—progressing from foundational Series/DataFrame operations to advanced transformations, aggregations, and real-world workflows.

---

## 📂 Repository Contents

| File | Description |
| :--- | :--- |
| **`pandas_practice.ipynb`** | Interactive workbook containing all **141 practice questions** across core to advanced Pandas topics (actively updated as solutions are completed). |
| **`pandas_solutions.ipynb`** | Complete reference notebook containing detailed solutions and answers for all 141 questions. |

---

## 🎯 Key Topics Covered

### 1. Foundations & Data Inspection
- Creating and indexing **Series** and **DataFrames**
- Reading and inspecting datasets (`head`, `tail`, `info`, `describe`, `shape`, `dtypes`)
- Understanding index labels, column names, and basic summary statistics

### 2. Selection, Indexing & Filtering
- Label-based (`.loc[]`) and position-based (`.iloc[]`) indexing
- Boolean indexing and multi-condition filtering (`&`, `|`, `~`, `.isin()`, `.between()`)
- Querying subsets cleanly with `.query()`

### 3. Data Cleaning & Preprocessing
- Detecting, handling, and imputing missing values (`isna`, `dropna`, `fillna`)
- Identifying and removing duplicate records (`duplicated`, `drop_duplicates`)
- Data type conversions (`astype`, numeric/datetime parsing)
- String cleaning and manipulation via the `.str` accessor

### 4. Sorting, Ranking & Column Transformations
- Single and multi-column sorting (`sort_values`, `sort_index`)
- Ranking values (`rank`) and extracting top/bottom records (`nlargest`, `nsmallest`)
- Creating **computed columns** and conditional logic (`np.where`, `np.select`, `map`, `apply`)

### 5. Aggregation, GroupBy & Window Operations
- Grouping data across single and multiple keys (`groupby`)
- Multi-metric aggregations using `.agg()` with named outputs
- Group-level transformations with `.transform()` and filtering with `.filter()`
- Reshaping and summarizing data with **pivot tables** (`pivot_table`, `crosstab`)

### 6. Merging, Joining & Reshaping
- Combining DataFrames vertically and horizontally (`concat`)
- Relational joins (`merge` — inner, left, right, outer)
- Reshaping between wide and long formats (`melt`, `pivot`, `stack`, `unstack`)

### 7. Time Series & Advanced Analysis
- Working with datetime indices, date component extraction (`.dt`), and filtering
- Resampling, rolling windows, shifting, and cumulative metrics (`cumsum`, `pct_change`)
- Writing clean, vectorized, and production-ready Pandas pipelines

---

## 🚀 How to Run Locally or in Colab

1. **Google Colab (No Setup Required):**  
   Open `pandas_practice.ipynb` or `pandas_solutions.ipynb` directly in Google Colab to run cells interactively.
2. **Local Jupyter Environment:**
   ```bash
   git clone [https://github.com/om-kale-26/pandas-practice-.git](https://github.com/om-kale-26/pandas-practice-.git)
   cd pandas-practice-
   jupyter notebook
