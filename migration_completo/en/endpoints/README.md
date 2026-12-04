# Endpoints

The Colombia Migration Query API provides the following main endpoints:

## Authentication
- **POST** `/auth` - Get a JWT access token (`grant_type`: `standalone:migration_co` or `standalone:govchecks`)

## Migration query
- **POST** `/govchecks/co/migration` - Query the status and details of a Colombian migration document (`CE`, `PPT`, or `PEP`)

## Base URLs by environment

| Environment | Base URL |
|-------------|----------|
| Production | `https://api.svi.becomedigital.net/api/v1` |

## Required headers

All requests (except `/auth`) must include:

```http
Content-Type: application/json
Authorization: Bearer <your_jwt_token>
```
