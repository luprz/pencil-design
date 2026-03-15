# Database Development Reference

Este documento detalla los procedimientos para realizar cambios en la base de datos y desarrollar nuevos features que involucren persistencia en CitaChat.

## Alembic Migrations

El proyecto utiliza Alembic para el control de versiones de la base de datos.

### Crear una migración
Para generar una migración automática basada en los cambios de tus modelos:
```bash
cd src/backend
uv run alembic revision --autogenerate -m "add_users_table"
```
*Revisa siempre el archivo generado en `migrations/versions/` para asegurar que los cambios son correctos.*

### Aplicar migraciones
Para actualizar la base de datos local a la última versión:
```bash
cd src/backend
uv run alembic upgrade head
```

## Pattern: Feature-Based Architecture

Seguimos una estructura por características en `src/backend/features/[feature_name]/`.

### Repository (`repository.py`)
Encargado de las operaciones directas con la base de datos.
- Usa `async`/`await`.
- Inyecta la sesión de la DB.
- No contiene lógica de negocio.

### Service (`service.py`)
Contiene la lógica de negocio y coordina llamadas al repositorio.
- Inyecta el repositorio.

### Schemas (`schemas.py`)
Define los modelos Pydantic para entrada/salida de API.

## Sincronización de skills
Tras cualquier cambio en el esquema (tablas, columnas, tipos), es **OBLIGATORIO** actualizar el archivo de referencia de la skill de consulta natural:
- Archivo: `.agent/skills/db-natural-query/references/schema.sql`

Esto asegura que el agente pueda seguir realizando consultas correctas en lenguaje natural.
