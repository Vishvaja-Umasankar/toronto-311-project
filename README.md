# Toronto 311 Service Requests: Data Pipeline and Resolution-Time Model

**An end-to-end data engineering and machine learning project on City of Toronto 311 service requests: ingest the open data into MySQL, check its quality, explore it and model how long requests take to resolve.**

`Python` · `pandas` · `SQLAlchemy` · `MySQL` · `REST API (CKAN)`

> **Status: work in progress.** Stage 1 (ingestion) is built. The rest is planned and marked below.

## Pipeline

| Stage | Status |
|---|---|
| 1. Download the data from the City of Toronto Open Data API | Done |
| 2. Load it into a MySQL raw table, with repair and reject handling | Done |
| 3. Clean the data and check its quality (SQL and pandas) | Planned |
| 4. Exploratory analysis | Planned |
| 5. Train and evaluate a resolution-time model | Planned |
| 6. Serve the model with an API and package it with Docker | Planned |

## What is built so far

- **API download** ([src/download_data.py](src/download_data.py)): asks the CKAN open-data API which files exist, picks "311 Service Requests 2025", downloads the ZIP and extracts it.
- **Reliable loading** ([src/load_raw.py](src/load_raw.py)): reads the CSV in 50,000-row batches into a MySQL table so it works on files too large for memory.
- **Data repair:** one division name, "Environment, Climate & Forestry", has an unquoted comma that splits it into two fields. The loader detects and repairs those rows instead of dropping them.
- **Reject table:** any row that still has the wrong number of fields goes to `sr_rejects` with its record number and raw text, so nothing is lost silently. The load prints counts of loaded, repaired and rejected rows.
- **Database access** ([src/db.py](src/db.py)): a SQLAlchemy engine whose credentials come from environment variables, never from the code.

## Data

City of Toronto Open Data, *311 Service Requests – Customer Initiated* (2025 file), accessed through the city's open-data API. Columns loaded: creation date, status, postal prefix, two intersections, ward, service request type, division and section. Data is published under the Open Government Licence – Toronto. It is not stored in this repo; the download script fetches it.

## Run it

```bash
pip install requests pandas sqlalchemy pymysql python-dotenv
```

Create a `.env` file (it is git-ignored) with your MySQL settings:

```
DB_USER=...
DB_PASSWORD=...
DB_HOST=localhost
DB_PORT=3306
DB_NAME=...
```

```bash
python src/db.py                 # check the database connection
python src/download_data.py      # download and unzip the data into data/raw
python src/load_raw.py           # load into MySQL (table sr_raw, rejects in sr_rejects)
```

## Author

Vishvaja Umasankar. Master's in Artificial Intelligence Design and Development, Seneca Polytechnic.
[LinkedIn](https://linkedin.com/in/vishvaja-umasankar-52933a180)
