# QA Portfolio

## api-tests: JSONPlaceholder

Colección de Postman con pruebas sobre la API pública https://jsonplaceholder.typicode.com

| Request | Qué verifica | Tipo |
|---|---|---|
| GET usuario existente | status 200 y name correcto | Positivo |
| GET usuario inexistente | status 404 | Negativo |
| POST crear post | status 201 y title devuelto | Positivo |
| GET post 1 | status 200, id y title | Positivo |

### Cómo ejecutarlo
1. Importar el archivo `.json` en Postman.
2. Ejecutar cada request o correr la colección completa.
