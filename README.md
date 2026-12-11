# ELK Stack – Search Logs Analytics


## Project Overview

This project implements a log processing and analytics pipeline using Elasticsearch, Logstash, and Kibana (ELK Stack 8.19.5).

It processes search service logs, validates and transforms records, separates valid and invalid data, and provides an interactive Kibana dashboard for analyzing request activity and system performance.

## Architecture

- **Elasticsearch:** Three-node cluster for storing and searching log data.
- **Logstash:** Reads JSONL records, validates fields, normalizes values, parses timestamps, and routes records.
- **Kibana:** Provides data exploration through Discover and an analytical dashboard.

## Data Processing

The pipeline performs the following operations:

- Reads `data/search_logs.jsonl`.
- Detects malformed JSON and invalid field types.
- Validates timestamps and response times.
- Converts `response_ms` to a numeric value.
- Normalizes city and platform names.
- Stores valid records in `search-logs-valid`.
- Stores invalid records and error reasons in `search-logs-invalid`.
- Uses deterministic document IDs to prevent duplicate documents during reprocessing.

Both indices use explicit mappings with `dynamic: strict`.

## Requirements

- Docker and Docker Compose
- At least 5.5 GB memory allocated to Docker

## How to Run

### 1. Start the ELK Stack

From the project directory:

```bash
docker compose up -d
```

Services:
- Elasticsearch: `http://localhost:9200`
- Kibana: `http://localhost:5601`
- Elasticsearch nodes: `es01`, `es02`, `es03`

### 2. Create Elasticsearch Indices

Open Kibana at `http://localhost:5601`.

In **Dev Tools**, create the following indices using their mapping files:

- `elasticsearch/mappings/search-logs-valid.json`
- `elasticsearch/mappings/search-logs-invalid.json`

### 3. Run Logstash

```bash
docker compose --profile ingest up -d logstash
```

Logstash automatically processes `data/search_logs.jsonl` and indexes valid and invalid records.

### 4. Explore the Data

In Kibana:

- Open **Discover**.
- Select `Search Logs Valid` or `Search Logs Invalid`.
- Set the time range to November 3, 2026.

### 5. Dashboard

The Kibana dashboard includes:

- Total Requests
- P90 Response Time
- Requests Distribution by City (Pie Chart)
- Requests Over Time (10-minute intervals)

## Validation Results

- Valid documents: **17,930**
- Invalid documents: **76**
- Total indexed documents: **18,006**
- Elasticsearch cluster health: **Green**
- Elasticsearch nodes: **3**
- Reprocessing test: No additional duplicate documents created.

## Stop the Stack

```bash
docker compose stop
```

To start the existing stack again:

```bash
docker compose start
```

**Note:** Keep the `.env` file private. Do not commit passwords or credentials to version control.
