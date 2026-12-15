# bl-product-service

Servicio de negocio principal del catálogo de productos. Implementa operaciones CRUD sobre una base de datos H2 persistente en archivo.

## Requisitos
- Java 17+
- Gradle (incluido vía `./gradlew`)

## Ejecución

### Ejecución normal (puerto 8081)
```bash
./gradlew bootRun
```

### Ejecución con retardo simulado (Escenario E8 - 3000 ms)
```bash
./gradlew bootRun --args='--app.delay-ms=3000'
```

## Consola H2
- **URL:** `http://localhost:8081/h2-console`
- **JDBC URL:** `jdbc:h2:file:./data/products`
- **User Name:** `sa`
- **Password:** *(dejar vacío)*

## Endpoints
- `POST /products` -> `201` (creado), `200` (idempotente), `409` (conflicto), `400` (inválido)
- `GET /products` -> `200`
- `GET /products/{id}` -> `200`, `404`
- `PUT /products/{id}` -> `200`, `400`, `404`
- `DELETE /products/{id}` -> `204`, `404`
