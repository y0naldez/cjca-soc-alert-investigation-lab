# Elastic/Kibana Ingestion

This guide explains how to start Elastic/Kibana with Docker and ingest the Aurelius Blue Alert Lab dataset.

This setup is intended for a local lab only. Do not use this insecure configuration in production.

## 1. Start Elastic and Kibana

From the directory containing `docker-compose.yml`, run:

```bash
docker compose up -d
```

Verify that Elasticsearch responds:

```bash
curl http://localhost:9200
```

Open Kibana in your browser:

```text
http://localhost:5601
```

## 2. Bulk API ingestion

```text
index_template.json
aurelius_all_events_bulk.ndjson
```

apply the index template first:

```bash
curl -H "Content-Type: application/json" -X PUT http://localhost:9200/_index_template/aurelius-blue-lab-template --data-binary @dataset/index_template.json
```

Then ingest the events:

```bash
curl -H "Content-Type: application/x-ndjson" --data-binary @aurelius_all_events_bulk.ndjson "http://localhost:9200/_bulk?pretty"
```



## 3. Validate ingestion

Confirm that the index contains 380 events:

```bash
curl "http://localhost:9200/aurelius-blue-lab/_count?pretty"
```

The expected response should include:

```json
{
  "count": 380
}
```

In the `_bulk` response, check that you see:

```json
"errors": false
```

## 4. Create the Kibana Data View

In Kibana, go to **Analytics > Discover > Create data view**.

Use these values:

```text
Name: aurelius-blue-lab
Index pattern: aurelius-blue-lab*
Timestamp field: @timestamp
```

Save it with **Save data view to Kibana**.

## 5. Discover time range

In **Discover**, select the `aurelius-blue-lab*` data view and set the lab time range:

```text
2025-07-18 08:00:00 UTC -> 2025-07-18 12:30:00 UTC
```

You should now see the 380 lab events.

## 6. Stop or reset the lab

To stop the containers without deleting data:

```bash
docker compose down
```

To delete the data and start from a clean environment:

```bash
docker compose down -v
```
