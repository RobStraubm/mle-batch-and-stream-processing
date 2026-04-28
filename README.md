# Introduction to Batch and Stream Processing

This repository shows the difference between batch and stream processing with a setup that is realistic enough to matter and small enough to run on your laptop. The beginner path is fully local and uses Python, `Polars`, `DuckDB` and `asyncio`. The advanced path in the repository is an optional `Redpanda` broker demo if you want to see a production-style event stream.

## Learning Map

```mermaid
flowchart LR
    A["Beginner path"] --> B["Batch with Polars"]
    A --> C["SQL with DuckDB"]
    A --> D["Streaming with asyncio.Queue"]
    B --> E["Local revenue report"]
    C --> E
    D --> F["Producer / consumer demo"]
    E --> G["Advanced path"]
    F --> G
    G --> H["Redpanda streaming demo"]
```

## Beginner Path

### Batch Processing

- [01 - Introduction to Polars](./01_batch_processing/01-intro-to-polars.ipynb): Learn how to load parquet data, inspect schemas, filter rows, and build simple grouped summaries with Polars.

- [02 - SQL with DuckDB](./01_batch_processing/02-intro-to-duckdb-sql.ipynb): Query local parquet files directly with SQL and practice grouped summaries without setting up a database.

- [03 - Build a Local Revenue Report](./01_batch_processing/03-build-a-local-batch-report.ipynb): Turn raw taxi trips into a monthly revenue report and connect the notebook workflow to the CLI script.

### Stream Processing

- [01 - Introduction to Stream Processing](./02_stream_processing/01-intro-to-stream-processing.ipynb): Use small taxi events to compare batch thinking with stream thinking, windows, and threshold-based routing.

- [02 - Producer and Consumer with asyncio](./02_stream_processing/02-producer-consumer-with-asyncio.ipynb): Build a lightweight producer-consumer demo with `asyncio.Queue` and watch windowed summaries update as events arrive.

### Supporting Scripts

- [src/data_ingestion.py](./src/data_ingestion.py): Download local parquet files for the lessons.

- [src/revenue_report.py](./src/revenue_report.py): Build a local monthly revenue report with DuckDB.

- [src/stream_demo.py](./src/stream_demo.py): Run a small end-to-end streaming demo with `asyncio.Queue`

## Advanced Path

The advanced path is optional. It is there to show how the same ideas appear once you are comfortable with the local version and want to try a real event broker.

- [Advanced Overview](./03_advanced_optional/README.md)
- [Redpanda Streaming Lessons](./03_advanced_optional/stream_processing/)

## Mermaid Diagrams

This repository contains Mermaid diagrams. If you want them to render in VS Code, we recommend installing the `Markdown Preview Mermaid Support` extension:

- [Install in VS Code](vscode:extension/bierner.markdown-mermaid)
- [View on Marketplace](https://marketplace.visualstudio.com/items?itemName=bierner.markdown-mermaid)

## Environment

Please make sure you **use this repository as a template** and set up a new virtual environment. You can use the following commands:

### **`macOS`**

```bash
  pyenv local 3.11.3
  python -m venv .venv
  source .venv/bin/activate
  python -m pip install --upgrade pip
  python -m pip install -r requirements.txt
  ```

### **`Windows`**

 For `PowerShell` CLI:

  ```PowerShell
  pyenv local 3.11.3
  python -m venv .venv
  .venv\Scripts\Activate.ps1
  python -m pip install --upgrade pip
  python -m pip install -r requirements.txt
  ```

  For `Git-Bash` CLI:

  ```bash
  pyenv local 3.11.3
  python -m venv .venv
  source .venv/Scripts/activate
  python -m pip install --upgrade pip
  python -m pip install -r requirements.txt
  ```

The [requirements.txt](requirements.txt) file contains all libraries and dependencies needed to execute the notebooks.

## Typical Beginner Workflow

### 1. Download a few months of local data

```bash
python src/data_ingestion.py --year 2025 --months 1 --months 2 --months 3 --output-dir data/raw
```

### 2. Explore the data in the batch notebooks

The batch notebooks read from `data/raw/` and introduce DataFrame transformations, SQL over parquet, and the final reporting task.

```mermaid
flowchart LR
    A["CloudFront parquet files"] --> B["src/data_ingestion.py"]
    B --> C["data/raw/*.parquet"]
    C --> D["Polars notebook"]
    C --> E["DuckDB notebook"]
    C --> F["src/revenue_report.py"]
    F --> G["data/output/revenue_report.parquet"]
```

### 3. Build the report from the command line

```bash
python src/revenue_report.py \
  --input "data/raw/yellow_tripdata_2025-*.parquet" \
  --output data/output/revenue_report.parquet
```

### 4. Run the streaming demo

Use the sample events:

```bash
python src/stream_demo.py
```

Or stream from a local parquet file:

```bash
python src/stream_demo.py --input data/raw/yellow_tripdata_2025-01.parquet --limit 12
```

```mermaid
flowchart LR
    A["Producer"] --> B["asyncio.Queue"]
    B --> C["Consumer"]
    C --> D["low_amount rides"]
    C --> E["high_amount rides"]
    C --> F["window summary"]
```

## Repository Layout

```text
01_batch_processing/   Beginner notebooks for local batch work
02_stream_processing/  Beginner notebooks for local streaming concepts
03_advanced_optional/  Optional Redpanda broker workflow
src/                   Reusable Python scripts for the lessons
```

## Learning Objectives

By the end of this repository, you should be able to:

- Explain the difference between batch processing and stream processing.
- Load and explore parquet data locally with Polars.
- Query local parquet files with DuckDB and SQL.
- Build a reusable monthly revenue report from raw taxi data.
- Model a simple producer-consumer workflow with `asyncio.Queue`.
- Understand how the local streaming examples relate to a broker-based system such as Redpanda.
