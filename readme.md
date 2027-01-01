# PySpark & Optimization (`suanki-pyspark-and-optimization`)

Hands-on Data Engineering lab notebooks covering **PySpark**, **Performance Optimization**, **Structured Streaming**, and **Advanced SQL** (via local DuckDB).

## Repository Highlights

* **PySpark Fundamentals & Joins:** External tables (CSV/Parquet), temp/global views, RDDs, DataFrames, complex types (`StructType`, `ArrayType`), and all join types.

* **Optimization & Internals:** Salting for data skew, broadcast joins, dynamic partitioning, bucketing, Spark executor memory architecture, and Spark UI stage/job analysis.

* **Structured Streaming (`08_structured_streaming/`):** Triggers (`availableNow`, `processingTime`, `maxFilesPerTrigger`), checkpointing, state stores, watermarking, tumbling/sliding windows, late & duplicate data handling, and reusable **`foreachBatch` simulation helpers**.

* **Advanced SQL (`09_inevitable_sql_concept/`):** In-process **DuckDB** practice lab with zero Docker/server overhead, custom `%%sql` cell magic, the 12-table Oracle Tutorial (OT) sample database, and gaps-and-islands/daily streak exercises.

## Project Structure

```
suanki-pyspark-and-optimization/
├── 01_basic/                          # PySpark basics & core DataFrame operations
├── 02_aggregation/                    # GroupBy, aggregations & window functions
├── 03_joines/                         # Join types & strategies
├── 04_data_sources/                   # CSV, Parquet, JSON & external tables
├── 05_spark_sql/                      # Spark SQL & temporary/global views
├── 06_low-level-api/                  # RDDs & low-level Spark APIs
├── 07_optimization/                   # Skew handling, salting, partitioning & bucketing
├── 08_structured_streaming/           # Streaming triggers, watermarking & state stores
│   └── helper/                        # Streaming & foreachBatch simulation helpers
├── 09_inevitable_sql_concept/         # Local DuckDB SQL practice lab & helper/
│   ├── helper/
│   │   ├── 01_sql_helper.ipynb        # Portable path resolver, lock-free run_sql() & %%sql magic
│   │   ├── ot_inserts_duckdb.sql      # DuckDB-compatible INSERT statements (OT sample DB)
│   │   ├── run_first_time.ipynb       # First-time DB initialization
│   │   └── sql_practice.db            # Local persistent DuckDB database
│   └── 10_daily_streak_practice.ipynb # Gaps & Islands (ROW_NUMBER & LAG + running SUM)
├── challenges/                        # End-to-end practice challenges
├── data/                              # Sample datasets & reference visuals
├── docker_installation_guide.ipynb    # Optional Docker setup guide
├── docker-compose.yml                 # Docker Compose configuration
├── project_setup_guide.md             # Full local environment setup instructions
├── requirements.txt                   # Python dependencies
├── setup_data.ipynb                   # Data setup notebook
└── README.md
```

## Quick Start

For full step-by-step instructions (virtual environment, JDK for PySpark, Jupyter kernel registration, and troubleshooting), see [**project_setup_guide.md**](./project_setup_guide.md).

### 1. Clone & Install Dependencies

```bash
git clone https://github.com/suankidev/suanki-pyspark-and-optimization.git
cd suanki-pyspark-and-optimization

python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### 2. Launch JupyterLab & Run the SQL Lab

Start JupyterLab from the **project root**:

```bash
jupyter lab
```

Inside any notebook in `09_inevitable_sql_concept/`, load the helper notebook:

```python
%run ./09_inevitable_sql_concept/helper/01_sql_helper.ipynb

# First-time setup or full reset (creates 12 OT tables + events table)
setup_ot_database()
```

Once initialized, run pure SQL using the custom `%%sql` cell magic:

```sql
%%sql
SELECT user_id, COUNT(*) AS event_count
FROM events
GROUP BY user_id;
```

## Key Helper Modules

### 1. Structured Streaming Helpers (`08_structured_streaming/helper/`)
* **Stream simulation:** Reusable utilities to simulate incremental micro-batches, late arrivals, and duplicate events locally.
* **`foreachBatch` inspection:** Helper functions to inspect micro-batch DataFrames, state evolution, and watermark progression during streaming runs.

### 2. SQL Lab Helper (`09_inevitable_sql_concept/helper/01_sql_helper.ipynb`)
* **Portable `helper/` resolution:** Uses `pathlib.Path` to locate `helper/sql_practice.db` from the project root or nested subfolders.
* **Zero lock conflicts:** Every helper function (`run_sql`, `list_tables`, `describe_table`, `show_row_counts`) uses `with duckdb.connect(...)` to release the file lock immediately after execution.
* **Custom `%%sql` magic:** Provides Databricks-style SQL cells without requiring `jupysql` or `grpcio-status`.

## Attribution

The SQL sample schema and data in `09_inevitable_sql_concept/` are adapted for DuckDB from the [Oracle Tutorial (OT) Sample Database](https://www.oracletutorial.com/getting-started/oracle-sample-database/) (educational use).