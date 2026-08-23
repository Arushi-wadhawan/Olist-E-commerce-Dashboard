## Problem statement
Leadership wants a single source of truth for core e-commerce KPIs (revenue, AOV, MoM growth),
answers on whether customers come back (retention/repeat-purchase), which product categories drive
revenue, and how logistics performance varies by region — built on top of properly joined,
production-shaped data rather than a single flat CSV.

## Dataset
- **Kaggle**: [Olist Brazilian E-Commerce](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
  (slug: `olistbr/brazilian-ecommerce` — matches the source doc)
- **Domain**: end-to-end e-commerce analytics & KPI tracking
- **Size**: 9 CSVs — orders, customers, order_items, order_payments, order_reviews, products,
  sellers, geolocation, category_translation — joined via `orders.order_id` /
  `order_items.product_id` / `customers.customer_id` / etc.

## Tech stack
| Layer | Tool |
|---|---|
| Storage | DuckDB (persisted to a single `data/olist.duckdb` file) |
| ETL | Python (`load_to_duckdb.py`, ~40 lines) |
| Analysis | SQL (DuckDB dialect) |
| Visualisation (notebook) | Matplotlib, Seaborn |
| Visualisation (dashboard) | Streamlit, Plotly |

## Architecture
SQL-first, same pattern as every project in this repo — with one difference: `db.py` connects to
the *persisted* `data/olist.duckdb` file built by `load_to_duckdb.py`, rather than loading CSVs
into an in-memory database on every run.
- [`load_to_duckdb.py`](./load_to_duckdb.py) — the ETL step: loads all 9 CSVs into one DuckDB file.
- [`queries.sql`](./queries.sql) — every analytical query, as named blocks.
- [`db.py`](./db.py) — connects to `olist.duckdb`, exposes `run_query()`.
- [`analysis.ipynb`](./analysis.ipynb) — narrative walkthrough with charts and interpretation.
- [`app.py`](./app.py) — Streamlit dashboard calling the same named queries.


