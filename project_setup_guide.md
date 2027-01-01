# Project Setup Guide (`suanki-pyspark-and-optimization`)

Local environment setup for running the **PySpark**, **Structured Streaming**, **Optimization**, and **DuckDB SQL (`09_inevitable_sql_concept/`)** notebooks.

---

## 1. Prerequisites

- **Python:** 3.11+ (3.12 or 3.13 works cleanly)
- **Java (JDK 11 or 17):** Required by PySpark (not required if you only run DuckDB SQL notebooks)
  ```bash
  java -version
  ```
- **Git**

---

## 2. Clone & Create Virtual Environment

```bash
git clone https://github.com/suankidev/suanki-pyspark-and-optimization.git
cd suanki-pyspark-and-optimization

python3 -m venv .venv
source .venv/bin/activate
```

---

## 3. Install Dependencies

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

Register the virtual environment as a Jupyter kernel (optional, recommended if you use multiple Python installs like Anaconda):

```bash
python -m ipykernel install --user --name=pyspark-opt --display-name "Python (pyspark-opt)"
```

---

## 4. Launch JupyterLab

Launch from the **project root** so all relative paths work consistently:

```bash
jupyter lab
```

> **Path Tip:** When launching from the project root, `Path.cwd()` resolves to `suanki-pyspark-and-optimization/`.
> Use the portable loader below in any notebook inside `09_inevitable_sql_concept/` so `%run` works regardless of whether you launch JupyterLab from the root or from inside the subfolder:
>
> ```python
> from pathlib import Path
>
> candidates = [
>     Path.cwd() / "helper" / "01_sql_helper.ipynb",
>     Path.cwd() / "09_inevitable_sql_concept" / "helper" / "01_sql_helper.ipynb",
> ]
> helper_path = next((p for p in candidates if p.exists()), None)
> if helper_path is None:
>     raise FileNotFoundError("Could not find 01_sql_helper.ipynb")
>
> %run {helper_path}
> ```

---

## 5. Initialize the Local DuckDB SQL Lab

Open `09_inevitable_sql_concept/helper/run_first_time.ipynb` (or any practice notebook after loading `01_sql_helper.ipynb`) and run:

```python
setup_ot_database()
```

This creates `09_inevitable_sql_concept/helper/sql_practice.db`, builds the 12 Oracle Tutorial sample tables plus the `events` table, and loads `ot_inserts_duckdb.sql`.

---

## 6. Quick Verification

Run this in a notebook cell to confirm both **DuckDB** and **PySpark** are working:

```sql
%%sql
SELECT COUNT(*) AS order_count FROM orders;
```

```python
from pyspark.sql import SparkSession

spark = SparkSession.builder.master("local[*]").appName("SetupCheck").getOrCreate()
spark.range(5).show()
spark.stop()
```

---

## 7. Troubleshooting

- **`OSError: File './helper/01_sql_helper.ipynb' not found`:** JupyterLab was launched from the project root. Use `%run ./09_inevitable_sql_concept/helper/01_sql_helper.ipynb` or the portable snippet in Step 4.
- **`IOException: Conflicting lock is held` (DuckDB):** Another open notebook kernel still holds a connection to `sql_practice.db`. Open **Running Terminals and Kernels** in JupyterLab's left sidebar and shut down the extra kernel.
- **PySpark `JAVA_HOME` error:** Set `JAVA_HOME` to your JDK 11/17 installation path before launching JupyterLab (e.g., `export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64`).