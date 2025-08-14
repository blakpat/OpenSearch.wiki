# Acceso a campos con puntos en Mustache para OpenSearch (`ctx.results`)

## Tabla de Contenidos

- [Problema](#problema)
- [Solución](#solución)
- [Explicación](#explicación)
- [Ejemplo completo](#ejemplo-completo)


En OpenSearch, al trabajar con **Watcher** o **Alerting** usando plantillas Mustache, es común acceder a campos dentro de `_source` usando:

`{{ctx.results.0.hits.hits.0._source.campo}}`


# Problema

Si un campo en `_source` contiene un punto en su nombre, por ejemplo:
```json
"_source": {
  "resource": {
    "service.name": "test.test"
  }
}
```

al intentar acceder así:


`{{ctx.results.0.hits.hits.0._source.resource.service.name}}`

El valor aparecerá en blanco.

Esto ocurre porque Mustache interpreta cada . como un nivel de anidamiento, y no como parte del nombre del campo.

# Solución

Para acceder correctamente, abre una sección sobre el objeto que contiene el campo, y luego referencia el nombre tal cual:
```text
{{#ctx.results.0.hits.hits}}
  {{#_source}}
    Body: {{body}}
    Service Name: {{#resource}}{{service.name}}{{/resource}}
    Span ID: {{spanId}}
    Trace ID: {{traceId}}
  {{/_source}}
{{/ctx.results.0.hits.hits}}
```
# Explicación

```text
{{#resource}} ... {{/resource}} abre el objeto resource.

```
Dentro, **{{service.name}}** es interpretado como nombre literal de campo y Mustache lo devuelve correctamente.

# Ejemplo

```json
{
  "hits": {
    "hits": [
      {
        "_source": {
          "body": "Mensaje de prueba",
          "resource": { "service.name": "test.test" },
          "spanId": "abc123",
          "traceId": "xyz789"
        }
      }
    ]
  }
}
```
Plantilla Mustache:

`{{#ctx.results.0.hits.hits}}`
  `{{#_source}}`
    `Body: {{body}}`
    `Service Name: {{#resource}}{{service.name}}{{/resource}}`
    `Span ID: {{spanId}}`
    `Trace ID: {{traceId}}`
  `{{/_source}}`
`{{/ctx.results.0.hits.hits}}`

**Salida:**
```text
Body: Mensaje de prueba
Service Name: test.test
Span ID: abc123
Trace ID: xyz789
```