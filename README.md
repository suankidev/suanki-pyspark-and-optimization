# PySpark & Optimization (`suanki-pyspark-and-optimization`)

Hands-on Data Engineering lab notebooks covering **PySpark**, **Performance Optimization**, **Structured Streaming** and **Advanced SQL** (via local DuckDB).

---

## Repository Highlights

- **PySpark Fundamentals & Joins:** External tables (CSV/Parquet), temp/global views, RDDs, DataFrames, complex types (`StructType`, `ArrayType`), and all join types.
- **Optimization & Internals:** Salting for data skew, broadcast joins, dynamic partitioning, bucketing, Spark executor memory architecture (unified/user/reserved/off-heap), and Spark UI stage/job analysis.
- **Structured Streaming:** Triggers (`availableNow`, `processingTime`, `maxFilesPerTrigger`), checkpointing, state stores, watermarking, tumbling/sliding windows, late & duplicate data handling, and `foreachBatch` simulation helpers.
- **Advanced SQL (`09_sql_concept/`):** In-process **DuckDB** practice lab with zero Docker/server overhead, custom `%%sql` cell magic, the 12-table Oracle Tutorial (OT) sample database, and gaps-and-islands/daily streak exercises.

---

## Project Structure

```text
suanki-pyspark-and-optimization/
├── 09_sql_concept/
│   ├── helper/
│   │   ├── 01_sql_helper.ipynb        # Portable DuckDB path resolver, lock-free run_sql(), %%sql magic & DB setup
│   │   ├── ot_inserts_duckdb.sql      # 2,981 DuckDB-compatible INSERT statements (OT sample DB)
│   │   └── sql_practice.db            # Local persistent DuckDB database (auto-created)
│   ├── 02_daily_streak_practice.ipynb # Gaps & Islands (ROW_NUMBER date-diff & LAG + running SUM)
│   └── ...
├── data/
│   └── pictures/                      # ER diagrams & reference visuals
└── README.md
```

*(Note: Update or add the numbered folders for your PySpark, Optimization, and Streaming notebooks as you push them.)*

---

## Quick Start

### 1. Clone & Set Up Environment
```bash
git clone https://github.com/suankidev/suanki-pyspark-and-optimization.git
cd suanki-pyspark-and-optimization

python -m venv pyspark-env
source pyspark-env/bin/activate
pip install duckdb pyspark pandas jupyter
```

### 2. Run the SQL Practice Lab (`09_sql_concept/`)
Open any notebook inside `09_sql_concept/` and run:

```python
%run ./helper/01_sql_helper.ipynb

# First-time setup or full reset (creates 12 OT tables + events table for streaks)
setup_ot_database()
```

Once initialized, query directly with `run_sql()` or the custom `%%sql` cell magic:

```sql
%%sql
SELECT user_id, COUNT(*) AS event_count
FROM events
GROUP BY user_id;
```

### Key Features of `01_sql_helper.ipynb`
- **Portable `helper/` resolution:** Automatically walks up parent directories using `pathlib.Path` to locate `helper/sql_practice.db` from any nested subfolder.
- **Zero lock conflicts:** Every helper function (`run_sql`, `list_tables`, `describe_table`, `show_row_counts`) uses `with duckdb.connect(...)` to immediately release the DuckDB file lock after execution.
- **No `jupysql` / Spark Connect dependency issues:** Custom `@register_cell_magic` provides Databricks-style `%%sql` cells without requiring `grpcio-status`.

---

## Advanced SQL Topics Covered (`09_sql_concept/`)
- **Gaps & Islands / Daily Streaks:** Handling same-day duplicates and gaps using both `ROW_NUMBER()` date subtraction and `LAG()` + running `SUM()` flags.
- **DML & Lakehouse Patterns:** `MERGE INTO` (CDC updates, stale-record filtering, deletes, inserts) and `UPSERT` (`ON CONFLICT`), structured to mirror Databricks Delta Lake SQL.
- **Window Functions & Aggregations:** `RANK`, `DENSE_RANK`, `ROW_NUMBER`, `QUALIFY`, rolling frames, `ROLLUP`, `CUBE`, and `FILTER (WHERE ...)`.
- **Recursive CTEs:** Org-chart hierarchies using `employees(employee_id, manager_id)` in the OT sample schema.

---

## Attribution
The SQL sample schema and data in `09_sql_concept/` are adapted for DuckDB from the [Oracle Tutorial (OT) Sample Database](https://www.oracletutorial.com/getting-started/oracle-sample-database/) (educational use).