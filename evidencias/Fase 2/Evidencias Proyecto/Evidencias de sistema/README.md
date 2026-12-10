# Evidencias de sistema

## Aplicación

| Componente | Ubicación |
|---|---|
| API REST (Java 21, Spring Boot 4.1) | [backend/](../../../../backend) |
| Aplicación móvil (Flutter, Android) | [mobile/](../../../../mobile) |
| Despliegue (Docker Compose, con TLS) | [docker-compose.yml](../../../../docker-compose.yml) · [docker-compose.tls.yml](../../../../docker-compose.tls.yml) · [deploy/](../../../../deploy) |
| Cómo levantarlo | [README.md](../../../../README.md) |

## Base de datos

| Componente | Ubicación |
|---|---|
| Migraciones Flyway (PostgreSQL 16) | [backend/src/main/resources/db/migration](../../../../backend/src/main/resources/db/migration) |
| Roles y base por empresa | [db/](../../../../db) |
| Datos de prueba | [docs/datos-prueba](../../../../docs/datos-prueba) |
