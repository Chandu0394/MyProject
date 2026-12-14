# MyProject: E-Commerce Transactions ETL to MySQL

An ETL project that loads raw e-commerce customer and transaction JSON into a normalized MySQL database, then queries and visualizes it in Jupyter notebooks.

## Pipeline

```text
datasets/customers.json ─┐
                         ├─► pandas (extract + split into entities) ─► MySQL `projectp0` ─► SQL queries ─► charts
datasets/transaction_logs.json ┘
```

1. **Create the database (`src/database_creation.ipynb`).** Drops and recreates the `projectp0` schema and creates 4 tables.
2. **Insert data (`src/data_insertion.ipynb`).** Reads both JSON files with pandas and splits the transaction log into products (deduplicated on `product_id`), orders and payments. Rows are inserted with parameterized `INSERT` statements.
3. **Retrieve data (`src/data_retrieval.ipynb`).** Queries the tables back into DataFrames.
4. **Process and visualize (`src/data_processing_and_visualization.ipynb`).** Covers cleaning, aggregation and charts.

## Data model

Defined in `data-models/schema.sql`. The ER diagram is in `data-models/erd_diagram.png`.

| Table | Key columns |
| :--- | :--- |
| `Customer` | `customer_id` (PK), `customer_name`, `country`, `city` |
| `Product` | `product_id` (PK), `product_name`, `product_category`, `price`, `ecommerce_website_name` |
| `Orders` | `order_id` (PK), `customer_id` (FK), `product_id` (FK), `qty`, `datetime` |
| `Payment` | `payment_txn_id` (PK), `order_id` (FK), `payment_type`, `payment_txn_success`, `failure_reason` |

![ER diagram](data-models/erd_diagram.png)

## Architecture

![Architecture diagram](architecture/architecture_diagram.png)

## Project structure

| Path | Purpose |
| :--- | :--- |
| `datasets/` | Source JSON: customers and transaction logs |
| `data-models/` | SQL schema and ER diagram |
| `architecture/` | Architecture diagram and description |
| `etl/` | ETL process notes |
| `src/` | Notebooks for each ETL stage |
| `MyProject.ipynb` | Full end-to-end notebook |

## Run

Prerequisites: Python 3.10+, a local MySQL server and Jupyter.

```bash
pip install pandas mysql-connector-python matplotlib seaborn jupyter
jupyter notebook
```

Update the MySQL `host`, `user` and `password` in the notebooks to match your local server. Then run them in order: `database_creation` → `data_insertion` → `data_retrieval` → `data_processing_and_visualization`. `data_insertion` expects `customers.json` and `transaction_logs.json` in the working directory, so copy them from `datasets/` or change the paths.

## Tech stack

Python, pandas, MySQL, mysql-connector-python, Jupyter, Matplotlib
