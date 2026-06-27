# Aurelius Blue Alert Lab

A fully synthetic defensive lab designed to practice alert triage in Elastic/Kibana. The scenario simulates **Aurelius Labs**, a fictional company where 20 alerts must be classified as **True Positive** or **False Positive** using log-based evidence.

All events, names, paths, IP addresses, users, hosts, and evidence are fictional. This lab is intended only for defensive training and log analysis practice.

---

## Requirements

Before running the lab, make sure you have the following installed:

* **Docker**
* **Docker Compose**
* **curl**

This lab uses Docker to run Elasticsearch and Kibana locally through the provided `docker-compose.yml` file.

You can verify that Docker is installed with:

```bash
docker --version
```

And verify Docker Compose with:

```bash
docker compose version
```


---

## Main Files

### `alerts/`

This folder contains the lab alerts and the explanation files for review.

- `alerts.md`: list of alerts to investigate.
- `alerts_answer_explanations_es.md`: explanations and answers in Spanish.
- `alerts_answer_explanations_en.md`: explanations and answers in English.

### `dataset/`

This folder contains the files that are loaded into Elasticsearch.

- `index_template.json`: index template/mapping.
- `aurelius_all_events_bulk.ndjson`: lab events in Bulk API format.

### `docs/`

This folder contains the ingestion tutorials.

- `ingesta_elastic_kibana_es.md`: guide in Spanish.
- `elastic_kibana_ingestion_en.md`: guide in English.

### `docker-compose.yml`

File used to run Elasticsearch and Kibana locally with Docker.

---

## Quick Ingestion with Docker

Start Elastic/Kibana:

```bash
docker compose up -d
```

Validate that Elasticsearch is responding:

```bash
curl http://localhost:9200
```

From the repository root:

1. Apply the template:

```bash
curl -H "Content-Type: application/json" -X PUT http://localhost:9200/_index_template/aurelius-blue-lab-template --data-binary @dataset/index_template.json
```

2. Ingest the events:

```bash
curl -H "Content-Type: application/x-ndjson" --data-binary @dataset/aurelius_all_events_bulk.ndjson "http://localhost:9200/_bulk?pretty"
```

Validate that the 380 events were loaded:

```bash
curl "http://localhost:9200/aurelius-blue-lab/_count?pretty"
```

The response should include:

```json
{
  "count": 380
}
```

## Create the Kibana Data View

In Kibana, go to **Analytics > Discover > Create data view**.

Use the following values:

```text
Name: aurelius-blue-lab
Index pattern: aurelius-blue-lab*
Timestamp field: @timestamp
```

Save the data view.

## Time Range in Discover

In Discover, use the following time range:

```text
2025-07-18 08:00:00 UTC -> 2025-07-18 12:30:00 UTC
```

With that time range, you should be able to see the lab events.
