# Ingesta en Elastic/Kibana

Esta guia explica como levantar Elastic/Kibana con Docker e ingestar el dataset del laboratorio Aurelius Blue Alert Lab.

El entorno esta pensado para laboratorio local. No uses esta configuracion sin seguridad en produccion.

## 1. Levantar Elastic y Kibana

Desde la carpeta donde esta `docker-compose.yml`, ejecuta:

```bash
docker compose up -d
```

Valida que Elasticsearch responda:

```bash
curl http://localhost:9200
```

Abre Kibana en el navegador:

```text
http://localhost:5601
```

## 2. Ingesta por Bulk API

```text
index_template.json
aurelius_all_events_bulk.ndjson
```

aplica primero el template:

```bash
curl -H "Content-Type: application/json" -X PUT http://localhost:9200/_index_template/aurelius-blue-lab-template --data-binary @index_template.json
```

Luego ingesta los eventos:

```bash
curl -H "Content-Type: application/x-ndjson" --data-binary @aurelius_all_events_bulk.ndjson "http://localhost:9200/_bulk?pretty"
```

## 3. Validar la ingesta

Confirma que el indice tenga 380 eventos:

```bash
curl "http://localhost:9200/aurelius-blue-lab/_count?pretty"
```

La salida esperada debe incluir:

```json
{
  "count": 380
}
```

En la respuesta del `_bulk`, revisa que aparezca:

```json
"errors": false
```

## 4. Crear el Data View en Kibana

En Kibana, ve a **Discover > Create data view**.

Usa estos valores:

```text
Name: aurelius-blue-lab
Index pattern: aurelius-blue-lab*
Timestamp field: @timestamp
```

Guarda con **Save data view to Kibana**.

## 5. Rango de tiempo en Discover

En **Discover**, selecciona el data view `aurelius-blue-lab*` y configura el rango de tiempo del laboratorio:

```text
2025-07-18 08:00:00 UTC -> 2025-07-18 12:30:00 UTC
```

Con eso deberias ver los 380 eventos del laboratorio.

## 6. Apagar o reiniciar el lab

Para apagar los contenedores sin borrar datos:

```bash
docker compose down
```

Para borrar tambien los datos y empezar desde cero:

```bash
docker compose down -v
```
