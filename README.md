# University Database Queries (Python & SQLite3)

A practical mini-project demonstrating idempotent database setup, data inspection with `pandas`, and secure, parameterized SQL querying using Python's built-in `sqlite3` library.

## Features & Best Practices
- **Idempotent Database Setup:** Uses `CREATE TABLE IF NOT EXISTS`, `INSERT OR IGNORE` / `INSERT OR REPLACE`, and `PRAGMA foreign_keys = ON` so the script can be safely re-run at any time.
- **SQL Injection Prevention:** All dynamic inputs use parameterized queries (`?`) rather than string formatting.
- **Safe Resource Management:** Wraps operations in context managers (`with sqlite3.connect(...)`) with explicit `conn.close()` calls.
- **Data Inspection:** Displays table contents cleanly using `pandas.read_sql_query()`.

## Database Schema
- **`dept`**: `deptno` (PRIMARY KEY), `dname`
- **`students`**: `roll` (PRIMARY KEY), `name`, `city`, `deptno` (FOREIGN KEY → `dept.deptno`)

## SQL Queries Covered
1. **Unique Cities:** `SELECT DISTINCT` to list all cities where students reside.
2. **Department Filtering:** `INNER JOIN` + parameterized `WHERE` with `UPPER()` to find students in a target department (e.g., `CSE`).
3. **Multi-Condition Filtering & NULL Handling:** Exclude students from a specific city (`MUM`) while safely handling `NULL` values (`!= ? OR IS NULL`).
4. **City-Level Aggregation:** `GROUP BY` + `COUNT(s.roll)` to count students per city for a chosen department (e.g., `ECE`).
5. **Group Comparison with Subquery:** `GROUP BY` + `HAVING` combined with a scalar subquery to find departments with higher strength than a target department.

## How to Run
1. Clone this repository or download `university_sql_queries.ipynb`.
2. Open the notebook in **Jupyter Notebook** or **Google Colab**.
3. Run all 3 cells in order—the first cell automatically creates and seeds `univ.db` (no binary `.db` file needed).
4. Enter department names when prompted (e.g., `CSE`, `Civil`, `ECE`).

## Tech Stack
- Python 3
- SQLite3 (`sqlite3`)
- Pandas (`pandas`)
