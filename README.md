# pipeline-container

Containerised ingestion step of a GCP weather data pipeline. It fetches hourly temperature forecasts from the Open-Meteo API and either uploads the raw JSON to Cloud Storage or writes it to a local folder. In the pipeline it runs as the Cloud Run Job `weather-ingest`.

Infrastructure for the full pipeline (Cloud Run, GCS, BigQuery, Scheduler, optional Composer) lives in [gcp-terraform-foundation](https://github.com/jayasurya1211/gcp-terraform-foundation).

## Configuration

| Variable | Default | Purpose |
|---|---|---|
| `LAT` | `17.38` | Latitude |
| `LON` | `78.48` | Longitude |
| `CITY` | `hyderabad` | Used in the output file name |
| `BUCKET_NAME` | unset | If set, upload to this GCS bucket. If unset, write a file locally |
| `OUT_DIR` | `/data` | Folder for local output (used only when `BUCKET_NAME` is unset) |

## Output

With `BUCKET_NAME` set, the JSON lands at:

```
raw/weather/dt=YYYY-MM-DD/<city>_<timestamp>.json
```

The `dt=` partition layout is read by a BigQuery external table (Hive partitioning).

## Run locally

```
docker build -t weather-pipeline:local .
docker run --rm -e OUT_DIR=/tmp/out weather-pipeline:local
```

Uploading to GCS needs Google credentials available to the container and `BUCKET_NAME` set.

## CI

GitHub Actions (`.github/workflows/docker.yml`) builds the image, runs the tests, and pushes it to Docker Hub as `jayasurya121100/weather-pipeline` with the tags `latest` and the commit SHA. It uses the repository secrets `DOCKERHUB_USERNAME` and `DOCKERHUB_TOKEN`. The Cloud Run Job uses a pinned tag from Artifact Registry for reproducible deploys.

## Layout

| Path | Purpose |
|---|---|
| `src/fetch_weather.py` | Fetch, name and write or upload logic |
| `tests/test_fetch.py` | Unit tests |
| `Dockerfile` | Python 3.11 slim image, runs as a non-root user |
| `requirements.txt` | Python dependencies |
