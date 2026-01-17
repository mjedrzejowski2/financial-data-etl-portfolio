# Financial Data ETL & Analysis Toolkit

A modular, production-ready toolkit for **Extract, Transform, Load (ETL)** and advanced **analysis** of financial time series data.  
Supports robust data ingestion, validation, transformation, and generation of reports and visualizations for stock market datasets (e.g., NYSE tickers).

---

## Features

- Automated ETL pipeline for historical financial data (Parquet input)
- Robust data validation (schema checking, timezone normalization, null/duplicate detection)
- Turnover and liquidity analysis
- Candlestick chart generation for any asset and date range
- CLI interface for all processing, analysis, and reporting tasks

---

## Project Structure & Main Modules

```
financial_analyzer/
│
├── main.py # CLI entry point
├── config.py # Global configuration
│
├── core/
│ └── etl_orchestrator.py # ETL orchestrator (batch processing pipeline)
│
├── data_io/ # Input/output and schema management
│ ├── parquet_reader.py
│ ├── parquet_writer.py
│ ├── file_validator.py
│ ├── metadata_updater.py
│ ├── ticker_extractor.py
│ ├── path_strategy.py
│ └── validators/
│   └── file_validator_steps.py.py
│
├── analysis/ # Analytics and reporting
│ ├── candlestick_visualizer.py
│ ├── liquidity_analyzer.py
│ └── turnover_calculator.py
│
├── auditing/ # Data quality and auditing
│ ├── quality_reporter.py
│ └── query_builder.py
│
├── summary/
│ └── summary_generator.py # Summary report generation
│
├── schemas/
│ ├── processing_summary.py
│ └── schema_definitions.py
│
├── processing/
│ └── historical_loader.py
│
└── utils/
  ├── storage.py
  ├── calendar_provider.py
  └── logger.py
    
```

### Module & File Overview


---

### Module & File Overview

| File / Module                          | Purpose                                                                 |
|----------------------------------------|-------------------------------------------------------------------------|
| **main.py**                            | Command-line interface, entry point for all functions                   |
| **config.py**                          | Global configuration: paths, thresholds, report settings                |
| **core/etl_orchestrator.py**           | Orchestrates the batch ETL pipeline                                     |
| **data_io/parquet_reader.py**          | Lazily reads Parquet files and performs initial validation              |
| **data_io/file_validator.py**          | Coordinates transformation and validation steps                         |
| **data_io/metadata_updater.py**        | Safely updates metadata in a concurrent/atomic way                      |
| **data_io/parquet_writer.py**          | Writes daily-partitioned Parquet files                                  |
| **data_io/ticker_extractor.py**        | Extracts ticker symbols from filenames                                  |
| **data_io/path_strategy.py**           | Defines Hive-style partitioned path strategies                          |
| **validators/file_validator_steps.py** | Contains transformation/validation steps (e.g., UtcNormalizer)          |
| **auditing/quality_reporter.py**       | Generates data quality reports using DuckDB                             |
| **auditing/query_builder.py**          | Builds SQL queries for validation and auditing                          |
| **analysis/candlestick_visualizer.py** | Creates candlestick (OHLC) charts for selected tickers/date ranges      |
| **analysis/liquidity_analyzer.py**     | Analyzes and visualizes asset liquidity                                 |
| **analysis/turnover_calculator.py**    | Calculates and reports asset turnover                                   |
| **schemas/schema_definitions.py**      | Defines all schemas and constants                                       |
| **schemas/processing_summary.py**      | Holds ETL results in a typed dataclass                                  |
| **processing/historical_loader.py**    | ETL worker for processing a single Parquet file                         |
| **summary/summary_generator.py**       | Generates summary Excel reports                                         |
| **utils/logger.py**                    | Sets up logging across the project                                      |
| **utils/calendar_provider.py**         | Provides reliable stock market calendar data                            |
| **utils/storage.py**                   | Handles low-level I/O (atomic, transactional, robust)                   |

---
## Quickstart: Virtual Environment (Recommended)

Before installing dependencies, it's strongly recommended to create a Python virtual environment.  
This keeps your project isolated and prevents conflicts with system packages.

### How to create and activate a virtual environment

```bash
# Create a new venv (in the current folder)
python -m venv .venv

# Activate the environment:
# On Windows:
venv\Scripts\Activate

# On macOS / Linux:
source venv/bin/activate

# You should see (venv) in your terminal prompt.

To **deactivate** the environment later, just run:
```bash
deactivate
```

---
## Installation

This project uses [`pyproject.toml`](pyproject.toml) for dependency management.  
You can install all dependencies using **pip** or **Poetry**.

### Option 1: Using pip (recommended for most users)
```bash
# From the project root (where pyproject.toml is)
pip install -e .
```

### Option 2: Using Poetry
```bash
pip install poetry          # if you don't have poetry
poetry install
```

---

## Usage

All features are available via the command-line interface (CLI):

```bash
cd src
python -m financial_analyzer.main <command> [options]
```

### **Available Commands**

| Command                         | Arguments                        | Description                                                                            |
|----------------------------------|-----------------------------------|----------------------------------------------------------------------------------------|
| `run-etl`                       | *(none)*                          | Runs the full ETL pipeline (load, validate, transform, store)                          |
| `generate-quality-report`        | *(none)*                          | Generates an hourly data quality report (CSV, completeness, gaps, duplicates, etc.)    |
| `run-etl-with-quality-report`    | *(none)*                          | Runs ETL and immediately generates a quality report                                    |
| `generate-turnover-report`       | `--force`, `--completeness` (optional)              | Calculates and saves asset turnover report; add `--force` to recalculate even if report exists or add `--completeness` to specify minimum data completeness threshold (float, from 0.0 to 1.0). Default: `0.85`.|
| `create-liquidity-chart`         | `--tickers`, `--top-n` (optional) | Plots liquidity chart for chosen tickers or the top-N most liquid assets               |
| `create-candlestick-chart`       | See below                         | Generates and saves a candlestick (OHLC) chart for the given asset (ticker) and date range. Supports time granularity (`H`, `D`, `W`, `M`) and completeness threshold for minimum data quality. |
| `create-summary`                 | *(none)*                          | Generates the final asset summary Excel report (overview of processed data)             |

### Command Details

#### `create-candlestick-chart`

Draws a candlestick (OHLC) chart for a selected asset in a specified date range.

| Argument         | Required | Description                                                                                  | Example                   |
|------------------|----------|----------------------------------------------------------------------------------------------|---------------------------|
| `ticker`         | Yes      | Symbol of the asset to plot (e.g. `AAPL`).                                                   | `AAPL`                    |
| `start_date`     | Yes      | Start date in ISO format `YYYY-MM-DD` (e.g. `2024-01-01`).                                   | `2024-01-01`              |
| `end_date`       | Yes      | End date in ISO format `YYYY-MM-DD` (e.g. `2024-06-30`).                                     | `2024-06-30`              |
| `--granularity`  | No       | Candlestick granularity:<br>`H` - Hourly<br>`D` - Daily *(default)*<br>`W` - Weekly<br>`M` - Monthly | `--granularity H`         |
| `--completeness` | No       | Minimum data completeness threshold (float, from 0.0 to 1.0). Default: `0.85`.               | `--completeness 0.95`     |

**Notes:**
- `start_date` and `end_date` **must** be in ISO 8601 format: `YYYY-MM-DD`.  
  Any other format (e.g. `DD.MM.YYYY`) will be rejected.
- **Granularity options:**
  - `'H'` : Hourly
  - `'D'` : Daily (default)
  - `'W'` : Weekly
  - `'M'` : Monthly
- **completeness**: The minimum data quality threshold required for a time window to be included in the chart. Range: `0.0` to `1.0`.

#### **Examples**

Basic (daily, default completeness):
```bash
python -m financial_analyzer.main create-candlestick-chart AAPL 2024-01-01 2024-06-30
```

Hourly, stricter completeness:
```bash
python -m financial_analyzer.main create-candlestick-chart AAPL 2024-01-01 2024-06-30 --granularity H --completeness 0.95
```

---

#### Other Commands — Examples

Run full ETL process:
```bash
python -m financial_analyzer.main run-etl
```

Generate a data quality report:
```bash
python -m financial_analyzer.main generate-quality-report
```

Run ETL and then immediately create a quality report:
```bash
python -m financial_analyzer.main run-etl-with-quality-report
```

Generate a turnover report (add --force to recalculate):
```bash
python -m financial_analyzer.main generate-turnover-report --force
```

Create a liquidity chart for top 10 most liquid tickers:
```bash
python -m financial_analyzer.main create-liquidity-chart --top-n 10
```

Create a liquidity chart for selected tickers:
```bash
python -m financial_analyzer.main create-liquidity-chart --tickers AAPL MSFT TSLA
```

Generate a summary report (Excel):
```bash
python -m financial_analyzer.main create-summary
```

---


## Typical Workflow

1. **Place your Parquet files** in the input directory (see `config.py` for paths).
2. **Run the ETL pipeline (run-etl)** to validate and structure the data.
3. **Analyze** the data with built-in tools (turnover, liquidity, charts).
4. **Generate reports and visualizations** for further insight or presentation.

---

## Configuration

Global parameters (input/output directories, thresholds, report paths, etc.)  
are defined in `config.py`.  
You can adjust these to fit your data locations and reporting needs.

---

## Requirements

- Python 3.11+
- (see `pyproject.toml` for details)

---
