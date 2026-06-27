# Aurelius Blue Alert Lab

Laboratorio defensivo y completamente sintético para practicar triage de alertas en Elastic/Kibana. El escenario simula a **Aurelius Labs**, una empresa ficticia donde se deben clasificar 20 alertas como **True Positive** o **False Positive** usando evidencia en logs.

Todos los eventos, nombres, rutas, IPs, usuarios, hosts y evidencias son ficticios. Este laboratorio está diseñado únicamente para entrenamiento defensivo y análisis de logs.

---

## Requisitos

Antes de ejecutar el laboratorio, asegúrate de tener instalado lo siguiente:

* **Docker**
* **Docker Compose**
* **curl**

Este laboratorio utiliza Docker para levantar Elasticsearch y Kibana localmente mediante el archivo `docker-compose.yml` incluido en el proyecto.

Puedes verificar que Docker esté instalado con:

```bash
docker --version
```

Y verificar Docker Compose con:

```bash
docker compose version
```

---


## Archivos principales

### `alerts/`

Aquí están las alertas del laboratorio y las explicaciones para revisión.

- `alerts.md`: lista de alertas para investigar.
- `alerts_answer_explanations_es.md`: explicaciones y respuestas en español.
- `alerts_answer_explanations_en.md`: explicaciones y respuestas en inglés.

### `dataset/`

Aquí están los archivos que se cargan en Elasticsearch.

- `index_template.json`: template/mapping del índice.
- `aurelius_all_events_bulk.ndjson`: eventos del laboratorio en formato Bulk API.

### `docs/`

Aquí están los tutoriales de ingesta.

- `ingesta_elastic_kibana_es.md`: guía en español.
- `elastic_kibana_ingestion_en.md`: guía en inglés.

### `docker-compose.yml`

Archivo para levantar Elasticsearch y Kibana localmente con Docker.

---

## Ingesta rápida con Docker

Levanta Elastic/Kibana:

```bash
docker compose up -d
```

Valida que Elasticsearch esté respondiendo:

```bash
curl http://localhost:9200
```

Desde la raíz del repositorio: 

1. Aplica el template:

```bash
curl -H "Content-Type: application/json" -X PUT http://localhost:9200/_index_template/aurelius-blue-lab-template --data-binary @dataset/index_template.json
```

2. Ingiere los eventos:

```bash
curl -H "Content-Type: application/x-ndjson" --data-binary @dataset/aurelius_all_events_bulk.ndjson "http://localhost:9200/_bulk?pretty"
```

Valida que se hayan cargado los 380 eventos:

```bash
curl "http://localhost:9200/aurelius-blue-lab/_count?pretty"
```

La respuesta debe incluir:

```json
{
  "count": 380
}
```

## Crear el Data View en Kibana

En Kibana, ve a **Analytics > Discover > Create data view**.

Usa estos valores:

```text
Name: aurelius-blue-lab
Index pattern: aurelius-blue-lab*
Timestamp field: @timestamp
```

Guarda el data view.

## Rango de tiempo en Discover

En Discover, usa este rango de tiempo:

```text
2025-07-18 08:00:00 UTC -> 2025-07-18 12:30:00 UTC
```

Con ese rango deberías ver los eventos del laboratorio.
