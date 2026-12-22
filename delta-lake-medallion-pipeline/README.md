# Sales ETL with Medallion Architecture (PySpark + Delta Lake)

A Bronze, Silver and Gold pipeline on Databricks that loads sales, employee and department CSV files into a small star schema.

## Layers

| Layer | What it does |
|---|---|
| Bronze | Loads raw sales as strings into Delta |
| Silver | Casts types and flags sales whose `employee_id` is not in the employee master |
| Gold | Builds `dim_departments`, `dim_employees` (each with an Unknown row), `fact_sales`, and totals by region and by department |

## Results

- 15 sales had no matching employee. They are kept and mapped to the Unknown member (211972.44 in total), so revenue is not lost.
- The original ID is preserved in `original_employee_id`.
- No sales rows had null key fields or duplicate `sale_id` values.

## Run it

Upload the three CSV files in `data/` (synthetic practice data) to `/Volumes/workspace/default/pyspark_project1_data`, then run `medallion_etl.ipynb` on Databricks.

## Limitations

- Full overwrite on each run, with no incremental loading.
- Employee and department files go straight to Gold, without their own Bronze and Silver tables.
