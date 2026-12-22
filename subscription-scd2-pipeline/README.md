# Subscription Pipeline with SCD Type 2 (PySpark + Delta Lake)

A small medallion pipeline on Databricks that keeps the history of subscribers’ plan and city changes, using synthetic data generated with Faker.

## Flow

| Notebook | What it does |
|---|---|
| `01_generate_data` | Creates two daily CSV files: 200 users, then 46 rows of changes, new users and duplicates |
| `02_bronze` | Loads raw strings into Delta, with load date and source file |
| `03_silver` | Casts types and removes duplicates on `user_id` + `updated_at` |
| `04_gold_scd2` | Builds `dim_user` (SCD Type 2 with `MERGE` and append) and `fact_usage` |

## Results

- Bronze: 246 rows. Silver: 243 rows.
- `dim_user`: 243 rows, 210 current, 33 closed versions.
- `fact_usage`: 300 events, joined to the user version valid on the event date.
- 1 event has no `user_key`: it is dated before that new user’s first version.

## Run it

Run the notebooks in order on Databricks. The paths expect a volume at `/Volumes/workspace/default/subscription_data`.

## Limitations

- Changes are tracked for `plan` and `city` only.
- Built for two daily batches with fixed load dates, not as a scheduled incremental job.
- Surrogate keys use a window with no partition, which would not scale to large data.
