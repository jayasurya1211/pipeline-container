# gcp-terraform-foundation

Terraform for a small GCP data platform: weather ingestion into Cloud Storage, raw and curated tables in BigQuery, and an optional Composer environment for orchestration.

- Project: de-project-512112
- Region: asia-south1
- State: GCS remote backend (bucket de-project-512112-tfstate, prefix foundation/state, versioned)

The ingestion container is built from [pipeline-container](https://github.com/jayasurya1211/pipeline-container).

## Architecture

```mermaid
flowchart LR
    SCH1["Cloud Scheduler 06:00 IST"] --> JOB["Cloud Run Job weather-ingest"]
    API["Open-Meteo API"] --> JOB
    AR["Artifact Registry pipeline-images"] --> JOB
    JOB -->|"runs as pipeline-sa"| RAW["GCS raw bucket raw/weather/dt=YYYY-MM-DD"]
    RAW --> EXT["BigQuery external table raw_weather"]
    SCH2["Cloud Scheduler 06:30 IST"] -->|"BigQuery jobs API"| CUR
    EXT -->|"MERGE sql/load_curated.sql"| CUR["BigQuery weather_hourly partitioned by forecast_time, clustered by city"]
    CUR --> LS["Looker Studio dashboard"]
    COMP["Cloud Composer optional, enable_composer toggle"] -.-> JOB
    TF["Terraform"] --> STATE["GCS state bucket tfstate"]
```

## Dashboard

![Weather Pipeline dashboard](docs/dashboard.png)

Looker Studio report on `de_pipeline_tf.weather_hourly`. Data refreshes daily: ingest at 06:00 IST, MERGE at 06:30 IST.

## Layout

| Path | Purpose |
|---|---|
| main.tf, variables.tf, outputs.tf | Provider, backend, shared locals and outputs |
| apis.tf | Enables required APIs with for_each (disable_on_destroy = false) |
| pipeline.tf | Raw bucket, pipeline-sa, objectCreator binding, Artifact Registry repo |
| cloudrun.tf | Cloud Run Job weather-ingest (runs as pipeline-sa, image pinned to a tag) |
| bigquery.tf | External raw table and curated weather_hourly table |
| scheduler.tf | Cloud Scheduler jobs (ingest 06:00 IST, MERGE 06:30 IST) with scheduler-sa |
| composer.tf | Composer 3 (small) with its service account and IAM; costs money while it exists |
| composer_iam.tf | IAM for the Composer environment |
| modules/data-lake | Reusable bucket and BigQuery dataset |
| sql/load_curated.sql | Idempotent MERGE from raw to curated |
| dags/hello_dag.py | Sample Airflow DAG |
| dags/weather_pipeline.py | Airflow DAG: run_ingest >> load_curated >> dq_checks |
| .github/workflows/terraform.yml | CI: fmt -check, init -backend=false, validate |

## Usage

```
terraform init
terraform fmt -check
terraform validate
terraform plan
terraform apply
```

Read the destroy count in every plan before applying. See the Makefile for shortcuts and copy terraform.tfvars.example to terraform.tfvars for local values.

## Operating notes

- Composer is optional (`enable_composer`, default false), takes about 19 minutes to create, and bills while it exists. Remove only Composer by setting the toggle to false and running a plain `terraform apply`. Never use `terraform destroy`. Afterwards check `gcloud composer environments list --locations=asia-south1`, `gcloud storage ls`, `bq ls`, and delete the leftover Composer bucket by hand.
- Run plan only on the branch or main whose code matches the state. Merge the PR before planning on main.
- terraform apply -target is for recovery only; it hides drift and pending changes.
- The Cloud Run image is built from the pipeline-container repo and pinned by tag (for example v1) for reproducible deploys.

## Roadmap

- CI plan job using Workload Identity Federation
- Alerting on failed runs
- Budget alert
- Consolidate the two raw buckets
- Dataflow transform and data quality checks