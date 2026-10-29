Servicio web RESTful implementado en `HistoricoRestService` con Jersey 2.35.

- **URL base:** `http://localhost:8080/imc-web-app/api`
- **Recurso:** `/historico`
- **Formatos:** `application/json` y `application/xml` (cabecera `Accept` y `Content-Type`)

## Endpoints

### 1. Histórico de un usuario
`GET /api/historico/{idUsuario}`

| Código | Significado |
|---|---|
| 200 OK | Lista de mediciones del usuario |
| 400 Bad Request | `idUsuario` menor o igual a 0 |
| 404 Not Found | El usuario no existe |
| 500 Internal Server Error | Fallo al consultar |

Ejemplo:
```
GET /imc-web-app/api/historico/1
Accept: application/json
```

Respuesta (los campos exactos pueden incluir alias como `masaCorporalKg`, `estaturaMetros` y `fechaRegistro`):
```json
[
  {
    "idRegistro": 3,
    "idUsuario": 1,
    "masaCorporal": 75.5,
    "estatura": 1.75,
    "valorImc": 24.65,
    "clasificacion": "Peso Normal (Saludable)",
    "fechaMedicion": "2025-02-23T08:30:00"
  }
]
```

### 2. Detalle de una medición
`GET /api/historico/detalle/{idRegistro}`

| Código | Significado |
|---|---|
| 200 OK | La medición solicitada |
| 400 Bad Request | `idRegistro` menor o igual a 0 |
| 404 Not Found | No existe la medición |

### 3. Registrar una medición
`POST /api/historico`

Cabecera: `Content-Type: application/json`

Cuerpo:
```json
{
  "idUsuario": 1,
  "masaCorporal": 74.0
}
```

El servicio busca al usuario, toma su estatura, calcula el IMC y la clasificación, guarda la medición y la devuelve.

| Código | Significado |
|---|---|
| 201 Created | Medición creada. Cabecera `Location: /api/historico/detalle/{id}` |
| 400 Bad Request | Datos incompletos o inválidos (`idUsuario` o `masaCorporal` menor o igual a 0) |
| 404 Not Found | El usuario no existe |
| 500 Internal Server Error | No se pudo guardar |

## Errores
Los errores 400 y 404 devuelven un objeto con `status`, `error` y `mensaje`:
```json
{
  "status": 404,
  "error": "Not Found",
  "mensaje": "No se encontró ningún usuario con el ID 99"
}
```

## Consumo desde la aplicación
`historial.jsp` consulta `GET /api/historico/{idUsuario}` con la API `fetch` al cargar la página y pinta la tabla en el navegador (Client-Side Rendering). El botón **Sincronizar vía REST JAX-RS** vuelve a cargar la tabla desde el servicio, y el visor JSON muestra la respuesta recibida.

## Pruebas rápidas
Con `curl`:
```bash
curl -H "Accept: application/json" http://localhost:8080/imc-web-app/api/historico/1

curl -X POST -H "Content-Type: application/json" \
     -d '{"idUsuario":1,"masaCorporal":74.0}' \
     http://localhost:8080/imc-web-app/api/historico
```
