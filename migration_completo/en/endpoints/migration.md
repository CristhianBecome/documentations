# Colombia Migration: document query

Query the status of a Colombian migration document (`CE`, `PPT`, or `PEP`) against the official authority.

## POST `/govchecks/co/migration`

**Full URL:** `POST https://api.svi.becomedigital.net/api/v1/govchecks/co/migration`

**Required grant type:** `standalone:migration_co` or `standalone:govchecks`

Request a token from **POST** [`/auth`](auth.md) using one of the allowed `grant_type` values before calling this endpoint. Your contract must have the Colombia Migration service enabled and available quota.

### Required headers

```http
Content-Type: application/json
Authorization: Bearer <access_token>
```

### Request body

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `contract_id` | integer | Yes | Your contract ID |
| `id_number` | string | Yes | Document number |
| `tipo_documento` | string | Yes | Document type: `CE`, `PPT`, or `PEP` |
| `expedition_date` | string (`YYYY-MM-DD`) | No | Issue date. Returned in `fecha_expedicion` |
| `identity_id` | integer | No | Identity ID, if the query is part of an onboarding flow |

### Example request

```bash
curl --location 'https://api.svi.becomedigital.net/api/v1/govchecks/co/migration' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer <access_token>' \
--data '{
    "id_number": "DUMMY_DOC_001",
    "tipo_documento": "CE",
    "contract_id": 999999
}'
```

### Successful response (200)

```json
{
    "timestamp": "2026-01-01T00:00:00.000000",
    "tipo_documento": "CE",
    "numero_documento": "DUMMY_DOC_001",
    "fecha_expedicion": null,
    "request_id": "N/A",
    "reachable": true,
    "http_status": 200,
    "latency_ms": 123.4,
    "codigo_respuesta": "CUS-001",
    "mensaje_respuesta": "Consulta Exitosa",
    "nombres": "DUMMY_NAME",
    "primer_apellido": "DUMMY_LASTNAME_1",
    "segundo_apellido": "DUMMY_LASTNAME_2",
    "fecha_nacimiento": "1990-01-01",
    "nacionalidad": "COL",
    "sexo": "M",
    "fecha_expedicion_doc": "2020-01-01",
    "fecha_vencimiento": "2030-01-01",
    "estado_documento": "Activo",
    "error_code_detectado": null,
    "error_message_detectado": null
}
```

#### Response fields

| Field | Description |
|-------|-------------|
| `timestamp` | Date and time of the query |
| `tipo_documento`, `numero_documento` | Queried document |
| `fecha_expedicion` | Value sent in `expedition_date`, or `null` |
| `reachable` | `true` if the official service responded |
| `http_status` | HTTP status code returned by the official service |
| `latency_ms` | Response time of the official service, in milliseconds |
| `codigo_respuesta` | `CUS-001` indicates a successful query. Other `CUS-xxx` codes indicate an unsuccessful result |
| `mensaje_respuesta` | Description of the response code |
| `nombres`, `primer_apellido`, `segundo_apellido` | Holder's name |
| `fecha_nacimiento` | Date of birth (`YYYY-MM-DD`) |
| `nacionalidad` | Country code (ISO alpha-3) |
| `sexo` | `M` or `F` |
| `fecha_expedicion_doc` | Issue date registered on the document |
| `fecha_vencimiento` | Document expiration date |
| `estado_documento` | Document status (for example, `Activo`) |
| `error_code_detectado`, `error_message_detectado` | Error code and message when `codigo_respuesta` is a `CUS-xxx` error. `null` when there is no error |

> **Note:** Fields not returned by the official service arrive as `"N/A"`.
>
> A `200` response with a `CUS-xxx` code other than `CUS-001` still counts as a completed query and deducts from your quota. Always validate `codigo_respuesta` and `estado_documento`.

### Error handling

| HTTP | Cause | Body |
|------|-------|------|
| `400` | The contract does not exist | `{"msg": "No se encontro el contrato"}` |
| `400` | You do not have access to the contract | `{"msg": "Acceso no autorizado para el contract_id solicitado"}` |
| `400` | The contract does not have this service enabled | `{"msg": "Contrato no disponible para este servicio"}` |
| `400` | The contract quota has been reached | `{"msg": "Límite de validaciones alcanzado"}` |
| `401` | Invalid or expired token | `{"detail": "Token invalid or expired"}` |
| `401` | The token does not contain an identity claim | `{"detail": "Token missing identity claim"}` |
| `403` | The token is not authorized for this operation | `{"detail": "This token is not authorized for this operation"}` |
| `403` | The token `grant_type` is not allowed for this endpoint | `{"detail": "Token grant type not authorized for this endpoint"}` |
| `403` | Origin not allowed for the token | `{"detail": "Origin not allowed for dashboard token"}` |
| `422` | A required field is missing or has an invalid type | `{"detail": [...]}` with per-field details |
| `500` | `tipo_documento` is not `CE`, `PPT`, or `PEP`, or the official service is unavailable | `{"msg": "Error al procesar la consulta de migración"}` |
| `500` | Internal error | `{"msg": "Error interno al procesar la consulta"}` |
