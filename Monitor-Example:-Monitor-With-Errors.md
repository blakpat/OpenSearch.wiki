# Monitor con Errores en OpenSearch y Acción Webhook

Esta entrada muestra cómo crear un **Monitor con errores** en OpenSearch y configurar una acción tipo **Webhook** para alertar vía un sistema externo (por ejemplo, Zendesk).

## Tabla de contenidos
1. [Descripción](#descripción)
2. [Definición del Monitor](#definición-del-monitor)
3. [Query del Monitor](#query-del-monitor)
4. [Condición del Trigger](#condición-del-trigger)
5. [Acción tipo Webhook](#acción-tipo-webhook)
6. [Explicación de Mustache](#explicación-de-mustache)
7. [Salida esperada](#salida-esperada)
8. [Notas adicionales](#notas-adicionales)


## Descripción
Este monitor detecta errores recientes en tus logs y envía una alerta vía Webhook cuando se cumple la condición.

**Nombre del monitor:** `Monitor With Errors`  
**Tipo de monitor:** Query-based  
**Frecuencia de ejecución:** Cada 5 minutos

---
## Definición de la Query
```json
{
  "size": 0,
  "query": {
    "bool": {
      "filter": [
        {
          "range": {
            "@timestamp": {
              "from": "{{period_end}}||-5m",
              "to": "{{period_end}}",
              "include_lower": true,
              "include_upper": true,
              "format": "epoch_millis",
              "boost": 1
            }
          }
        },
        {
          "match_phrase": {
            "severity.text": {
              "query": "ERROR",
              "slop": 0,
              "zero_terms_query": "NONE",
              "boost": 1
            }
          }
        },
        {
          "match_phrase": {
            "resource.host.name": {
              "query": "PRO",
              "slop": 0,
              "zero_terms_query": "NONE",
              "boost": 1
            }
          }
        }
      ],
      "must_not": [
        {
          "prefix": {
            "body.keyword": {
              "value": "Error checking image :",
              "boost": 1
            }
          }
        }
      ],
      "adjust_pure_negative": true,
      "boost": 1
    }
  },
  "aggregations": {
    "errors_by_body": {
      "terms": {
        "field": "body.keyword",
        "size": 1,
        "min_doc_count": 1,
        "shard_min_doc_count": 0,
        "show_term_doc_count_error": false,
        "order": [
          { "_count": "desc" },
          { "_key": "asc" }
        ]
      },
      "aggregations": {
        "top_hit_example": {
          "top_hits": {
            "from": 0,
            "size": 5,
            "version": false,
            "seq_no_primary_term": false,
            "explain": false
          }
        }
      }
    }
  }
}
```
## Explicación de la query del monitor de errores

| Sección | Descripción |
|---------|-------------|
| **Rango de tiempo** | `"range": { "@timestamp": { "from": "{{period_end}}||-5m", "to": "{{period_end}}", "format": "epoch_millis" } }`<br>Busca eventos en los últimos **5 minutos** antes de `period_end`. Ajustable (p. ej., `-10m`, `-1h`). |
| **Filtro por severidad** | `"match_phrase": { "severity.text": { "query": "ERROR" } }`<br>Incluye solo eventos con severidad exacta `"ERROR"`. |
| **Filtro por host** | `"match_phrase": { "resource.host.name": { "query": "<HOST_PATTERN>" } }`<br>Restringe por host o patrón (ej.: `PRO`, `srv-prod-*`). |
| **Exclusiones** | `"must_not": [ { "prefix": { "body.keyword": { "value": "<PREFIX_A_EXCLUIR>" } } } ]`<br>Ignora mensajes cuyo `body` comience con el prefijo indicado (ruido conocido). |
| **Agregación principal** | `"terms": { "field": "body.keyword", "size": 1, "order": [{ "_count": "desc" }, { "_key": "asc" }] }`<br>Agrupa por mensaje exacto (`body.keyword`) y devuelve el error más frecuente (`size: 1`). |
| **Ejemplos por error** | `"top_hits": { "size": 5 }`<br>Devuelve hasta **5 documentos de ejemplo** por cada bucket. |

## Campos que se deben adaptar en la Query

| Ubicación en la Query | Campo | Valor de ejemplo | Descripción | Qué modificar |
|-----------------------|-------|------------------|-------------|--------------|
| `filter → match_phrase → severity.text.query` | `"ERROR"` | `"ERROR"` | Nivel de severidad de los eventos que se quiere detectar. | Cambiar según el nivel deseado (`"WARN"`, `"CRITICAL"`, etc.). |
| `filter → match_phrase → resource.host.name.query` | `"PRO"` | `"PRO"` | Nombre o patrón del host donde buscar errores. | Cambiar por el nombre real del host o usar otro filtro más amplio. |
| `range → @timestamp.from` | `{{period_end}}||-5m` | Últimos 5 minutos | Periodo de tiempo relativo para la búsqueda. | Ajustar el tiempo de búsqueda (`-10m`, `-1h`, etc.). |
| `must_not → prefix → body.keyword.value` | `"Error checking image :"` | Mensaje a excluir | Frase inicial del texto del error que se quiere ignorar. | Cambiar o eliminar si no aplica en el entorno. |
| `aggregations → errors_by_body.terms.size` | `1` | 1 bucket | Cantidad de grupos (tipos de error) que devolver. | Aumentar si quieres varios tipos de error. |
| `aggregations → top_hit_example.top_hits.size` | `5` | 5 documentos | Cantidad de ejemplos por cada error encontrado. | Ajustar si se necesitan más o menos ejemplos. |


## Definición del WeebHook

```text
{
  "ticket": {
    "subject": "[Monitor] Errores encontrados - {{ctx.results.0.aggregations.errors_by_body.buckets.0.key}}",
    "comment": {
      "body": "🕒 **Fecha y hora:** {{ctx.periodStart}} END: {{ctx.periodEnd}}\n
❗ **Severidad:** Alta\n
📖 **Descripción:** Alerta: Errors per minute\n
🌐 **Enlace a la alerta:** [Ver alerta]()\n
🔍 **Detalles de los resultados:**\n
{{#ctx.results.0.aggregations.errors_by_body.buckets}}
{{#top_hit_example.hits.hits}}
➡️ **Body:** {{_source.body}}\n
➡️ **Host Name:** {{#_source}}{{#resource}}{{host.name}}{{/resource}}{{/_source}}\n
➡️ **Service Name:** {{#_source}}{{#resource}}{{service.name}}{{/resource}}{{/_source}}\n
➡️ **Span ID:** {{_source.spanId}}\n
➡️ **Trace ID:** {{_source.traceId}}\n
{{/top_hit_example.hits.hits}}
{{/ctx.results.0.aggregations.errors_by_body.buckets}}
➡️ **Full Result:** {{ctx.results}}"
    },
    "priority": "normal"
  }
}

```
## Resultado del WeebHook en Zendesk
```text
[Monitor] Errores encontrados - Connection timeout to DB

🕒 Fecha y hora: 2025-08-14T10:00:00Z END: 2025-08-14T10:05:00Z

❗ Severidad: Alta

📖 Descripción: Alerta: Errors per minute

🌐 Enlace a la alerta: https://opensearch.example.com/app/alerts/monitor/123

🔍 Detalles de los resultados:
➡️ Body: Connection timeout to DB
➡️ Host Name: prod-app-01
➡️ Service Name: api-orders
➡️ Span ID: abc123
➡️ Trace ID: xyz789

➡️ Full Result: { ...payload de ctx.results... }
```