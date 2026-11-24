## Dashboard

![Weather Pipeline dashboard](docs/dashboard.png)

Looker Studio report on `de_pipeline_tf.weather_hourly` (partitioned by `forecast_time`, clustered by `city`). Data refreshes daily: ingest at 06:00 IST, MERGE at 06:30 IST.
