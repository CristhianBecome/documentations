# Endpoints

La API de Consulta de Migración Colombia proporciona los siguientes endpoints principales:

## Autenticación
- **POST** `/auth` - Obtener token de acceso JWT (`grant_type`: `standalone:migration_co` o `standalone:govchecks`)

## Consulta de migración
- **POST** `/govchecks/co/migration` - Consulta del estado y datos de un documento migratorio colombiano (`CE`, `PPT` o `PEP`)

## URLs base por ambiente

| Ambiente | URL Base |
|----------|----------|
| Producción | `https://api.svi.becomedigital.net/api/v1` |

## Headers requeridos

Todas las solicitudes (excepto `/auth`) deben incluir:

```http
Content-Type: application/json
Authorization: Bearer <tu_jwt_token>
```
