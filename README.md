# Sparkify Cassandra Data Modeling

> Query-driven Apache Cassandra data modeling project that transforms Sparkify event logs into a denormalized dataset and optimized tables for session, user, and song-listener analytics.

[![Python](https://img.shields.io/badge/Python-3.x-blue.svg)](#)
[![Database](https://img.shields.io/badge/Database-Apache%20Cassandra-orange.svg)](#)
[![Status](https://img.shields.io/badge/Status-Completed-brightgreen.svg)](#)

## Overview

This project models Sparkify music streaming event data in Apache Cassandra so the analytics team can answer specific listening-history questions efficiently. The implementation uses a Python-based ETL workflow inside a Jupyter notebook to combine raw CSV event logs into a denormalized file and then load that data into query-oriented Cassandra tables.

The notebook is built around three required business queries, so the schema design follows Cassandra best practices: model tables for the reads you need, choose primary keys intentionally, and avoid `ALLOW FILTERING`. The final workflow demonstrates how partition keys and clustering columns support fast lookups for session activity, user-session playback history, and song-level listener retrieval.

## Key Features

### Core Capabilities
- **ETL preprocessing pipeline**: Reads partitioned event log CSV files from `event_data/` and creates a denormalized `event_data_new.csv` file for loading into Cassandra.
- **Query-first schema design**: Builds three separate Cassandra tables tailored to the exact analytics questions required by the project.
- **Notebook-based validation**: Executes the required `SELECT` statements and shows the returned results directly in notebook output cells.

### Advanced Features
- **Cassandra-aware primary keys**: Uses partition and clustering keys that match access patterns instead of relying on post-filtering.
- **Repeatable setup and cleanup**: Uses `IF NOT EXISTS` for keyspace and table creation and drops the tables at the end of the notebook.

## Problem Statement

Sparkify stores song-play activity in CSV event logs, but that raw layout is not suitable for the analytics team’s target questions. The challenge is to design an Apache Cassandra data model that supports exact query patterns efficiently while respecting NoSQL modeling constraints such as query-based table design and carefully chosen primary keys.

## Objectives

- Build a preprocessing step that consolidates raw event logs into a denormalized CSV file.
- Create an Apache Cassandra keyspace and three query-specific tables.
- Load the processed records and validate the required analytics queries without `ALLOW FILTERING`.

## Results

| Check | Result |
|--------|--------|
| Source event files | 30 daily CSV files in `event_data/` |
| Generated ETL output | `event_data_new.csv` with 6,821 total lines including the header |
| Cassandra keyspace | `udacity` |
| Query tables created | 3 |
| Validation status | All 3 required queries returned results in the notebook output |

Interpretation:
- Best outcome: **The notebook demonstrates a complete end-to-end ETL and Cassandra loading workflow for all required queries.**
- Main takeaway: **The schema is correctly modeled around access patterns rather than a normalized relational design.**
- Limitation: **Execution depends on a local Apache Cassandra instance being available.**

## Demo / Outputs

Real outputs validated in the notebook:

- Notebook: `Project_1B_ Project.ipynb`
- Generated ETL file: `event_data_new.csv` created during notebook execution
- Reference image: `images/image_event_datafile_new.jpg`

Required query checks shown in saved notebook outputs:

- Query 1 returned: `Faithless | Music Matters (Mark Knight Dub) | 495.30731201171875`
- Query 2 returned four songs for user `Sylvie Cruz` in session `182`
- Query 3 returned listeners `Jacqueline Lynch`, `Tegan Levine`, and `Sara Johnson` for `All Hands Against His Own`

## Tech Stack

**Languages & Tools**
- Python
- Jupyter Notebook
- Apache Cassandra
- Git, GitHub

**Libraries**
- pandas
- NumPy
- cassandra-driver
- csv, glob, os

## Project Structure

```text
SparkifyCassandraDataModeling/
├── README.md
├── .gitignore
├── Project_1B_ Project.ipynb
├── event_data/
│   ├── 2018-11-01-events.csv
│   ├── ...
│   └── 2018-11-30-events.csv
└── images/
    └── image_event_datafile_new.jpg
```

Ignored files such as generated CSV outputs and course instruction markdown files are intentionally not listed above.

## File Guide

| File / Folder | Purpose |
|---------------|---------|
| `Project_1B_ Project.ipynb` | Main notebook containing ETL, Cassandra schema creation, inserts, query validation, and cleanup |
| `event_data/` | Raw Sparkify event log CSV files partitioned by date |
| `images/` | Supporting image used in the notebook to illustrate the denormalized CSV output |
| `.gitignore` | Excludes generated CSV files and other non-public project artifacts from Git tracking |

## Dataset

- **Dataset name:** Sparkify event log data
- **Source:** Project-provided dataset used in the Udacity workspace
- **Format:** CSV event logs partitioned by date
- **Size:** 30 source CSV files, transformed into a denormalized file with 6,821 total lines including the header
- **Target use:** Support three analytics queries about song plays, session activity, and user listening history

## Methodology

1. Discover all raw event CSV files in the `event_data/` directory.
2. Read and combine the source files into a denormalized `event_data_new.csv`.
3. Connect to a local Apache Cassandra cluster and create the `udacity` keyspace.
4. Create three tables modeled for the required read patterns.
5. Insert records from the denormalized CSV into each target table.
6. Run the required `SELECT` statements to validate the design.
7. Drop the tables and close the Cassandra session.

## Architecture / Pipeline

```text
event_data/*.csv -> Python preprocessing -> event_data_new.csv -> Cassandra keyspace/table creation -> row inserts -> query validation
```

## Setup

### Prerequisites

- Python 3
- Apache Cassandra running locally and reachable on `127.0.0.1`
- Jupyter Notebook or JupyterLab

### Installation

```bash
pip3 install pandas numpy cassandra-driver notebook
```

## How to Run

### 1. Clone the repository

```bash
git clone https://github.com/gour6380/SparkifyCassandraDataModeling.git
cd SparkifyCassandraDataModeling
```

### 2. Start Apache Cassandra

Make sure your local Cassandra service is running before executing the notebook so the connection to `127.0.0.1` succeeds.

### 3. Open the notebook

```bash
jupyter notebook "Project_1B_ Project.ipynb"
```

### 4. Run the notebook from top to bottom

Execute all cells in order to:

- generate `event_data_new.csv`
- create the `udacity` keyspace
- build and populate the three Cassandra tables
- run the required validation queries
- drop the tables during cleanup

## Expected Outcome

After running the notebook successfully, you should see:

- a generated `event_data_new.csv` file used as the ETL staging output
- a Cassandra keyspace named `udacity`
- three query-specific tables loaded with event records
- printed query results matching the required Sparkify analytics questions

### Outcome Files Produced

| File / Folder | What It Contains | Why It Matters |
|---------------|------------------|----------------|
| `event_data_new.csv` | Denormalized event log built from the raw source files | Serves as the staging dataset for Cassandra inserts |
| `Project_1B_ Project.ipynb` | Executable ETL and data-modeling workflow | Main project deliverable and proof of implementation |
| `images/image_event_datafile_new.jpg` | Example snapshot of the denormalized CSV structure | Helps explain the preprocessing output |

## Testing / Validation

Validation is built directly into the notebook through the three required queries:

- Retrieve artist, song, and length for `sessionId = 338` and `itemInSession = 4`
- Retrieve artist, song, and user name for `userId = 10` and `sessionId = 182`
- Retrieve all users who listened to `All Hands Against His Own`

The saved notebook output shows successful results for each query and does not use `ALLOW FILTERING`.

## Challenges and Learnings

- Biggest challenge: Modeling for Cassandra requires designing tables around exact queries instead of normalizing first.
- What improved the solution: Choosing partition and clustering keys directly from the access patterns made each query straightforward.
- Key learning: In Cassandra, schema design and query design are tightly coupled.

## Limitations

- The implementation is delivered as a notebook rather than modular production scripts.
- A local Apache Cassandra instance is required to rerun the workflow.
- The generated CSV staging file is not kept as a tracked repository artifact because it is produced by the notebook.

## Future Improvements

- Refactor the notebook into reusable Python scripts or modules.
- Add a `requirements.txt` file for simpler environment setup.
- Parameterize the keyspace and input paths for easier reuse.

## Acknowledgements

- Udacity Data Engineering Nanodegree project materials
- Sparkify event log dataset provided with the project
- Apache Cassandra Python driver
