# RetoTecnicoSWAPI

API serverless en Node.js para consultar y guardar personajes de Star Wars. Usa AWS Lambda y DynamoDB. Al consultar un identificador, primero busca en DynamoDB. Si falta, consulta SWAPI, traduce atributos como `name` y `height` a `nombre` y `altura`, y guarda el resultado.

## Endpoints

| Método y ruta | Resultado |
| --- | --- |
| `GET /characters/{id}` | Busca el personaje en DynamoDB o lo incorpora desde SWAPI si está disponible. |
| `POST /characters` | Guarda un personaje enviado en JSON y devuelve el registro con un identificador nuevo. |
| `GET /swagger` | Abre la interfaz Swagger publicada por el servicio. |

Las rutas de despliegue están en [serverless.yml](serverless.yml).

## Ejemplo con un despliegue propio

Con `BASE_URL` apuntando a la URL del servicio desplegado, envía un personaje de ejemplo:

```bash
curl -X POST "$BASE_URL/characters" \
  -H 'Content-Type: application/json' \
  -d '{"name":"Luke Skywalker","height":"172"}'
```

La respuesta incluye un `id` generado, `"nombre":"Luke Skywalker"` y `"altura":"172"`. Puedes usar ese identificador para consultar el registro mediante `GET /characters/{id}`.

## Pruebas y despliegue

Con Node.js 20, instala las dependencias y ejecuta las pruebas de Jest:

```bash
npm ci
npm test
```

Las pruebas de [tests](tests/) cubren la escritura en DynamoDB, las consultas desde la tabla, la recuperación desde SWAPI y los casos de error.

Si vas a desplegarlo, revisa la región, la configuración de IAM y el nombre de la tabla en [serverless.yml](serverless.yml) para tu propia cuenta de AWS. Los controladores de Lambda están en [handlers/handler.js](handlers/handler.js).
