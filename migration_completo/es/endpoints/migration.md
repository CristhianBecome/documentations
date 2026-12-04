# Migración Colombia: consulta de documento

Consulta el estado de un documento migratorio colombiano (`CE`, `PPT` o `PEP`) ante la autoridad oficial.

## POST `/govchecks/co/migration`

**URL completa:** `POST https://api.svi.becomedigital.net/api/v1/govchecks/co/migration`

**Grant type requerido:** `standalone:migration_co` o `standalone:govchecks`

Solicita el token en **POST** [`/auth`](auth.md) con alguno de los `grant_type` permitidos antes de llamar a este endpoint. Tu contrato debe tener el servicio de Migración Colombia habilitado y con cupo disponible.

### Headers requeridos

```http
Content-Type: application/json
Authorization: Bearer <access_token>
```

### Parámetros del body

| Campo | Tipo | Obligatorio | Descripción |
|-------|------|-------------|-------------|
| `contract_id` | integer | Sí | ID de tu contrato |
| `id_number` | string | Sí | Número del documento |
| `tipo_documento` | string | Sí | Tipo de documento: `CE`, `PPT` o `PEP` |
| `expedition_date` | string (`YYYY-MM-DD`) | No | Fecha de expedición. Se devuelve en `fecha_expedicion` |
| `identity_id` | integer | No | ID de la identidad, si la consulta es parte de un flujo de onboarding |

### Ejemplo de solicitud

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

### Respuesta exitosa (200)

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
    "nombres": "NOMBRE_DUMMY",
    "primer_apellido": "APELLIDO_DUMMY_1",
    "segundo_apellido": "APELLIDO_DUMMY_2",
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

#### Campos de la respuesta

| Campo | Descripción |
|-------|-------------|
| `timestamp` | Fecha y hora de la consulta |
| `tipo_documento`, `numero_documento` | Documento consultado |
| `fecha_expedicion` | Valor enviado en `expedition_date`, o `null` |
| `reachable` | `true` si el servicio oficial respondió |
| `http_status` | Código HTTP de la respuesta del servicio oficial |
| `latency_ms` | Tiempo de respuesta del servicio oficial, en milisegundos |
| `codigo_respuesta` | `CUS-001` indica consulta exitosa. Otros `CUS-xxx` indican un resultado no exitoso |
| `mensaje_respuesta` | Descripción del código |
| `nombres`, `primer_apellido`, `segundo_apellido` | Nombre del titular |
| `fecha_nacimiento` | Fecha de nacimiento (`YYYY-MM-DD`) |
| `nacionalidad` | Código de país (ISO alfa-3) |
| `sexo` | `M` o `F` |
| `fecha_expedicion_doc` | Fecha de expedición registrada en el documento |
| `fecha_vencimiento` | Fecha de vencimiento del documento |
| `estado_documento` | Estado del documento (por ejemplo, `Activo`) |
| `error_code_detectado`, `error_message_detectado` | Código y mensaje cuando `codigo_respuesta` es un error `CUS-xxx`. Si no hay error, son `null` |

> **Nota:** Los campos que el servicio oficial no devuelve llegan como `"N/A"`.
>
> Una respuesta `200` con un código `CUS-xxx` distinto de `CUS-001` también cuenta como consulta realizada y descuenta de tu cupo. Valida siempre `codigo_respuesta` y `estado_documento`.

### Manejo de errores

| HTTP | Causa | Body |
|------|-------|------|
| `400` | El contrato no existe | `{"msg": "No se encontro el contrato"}` |
| `400` | No tienes acceso al contrato | `{"msg": "Acceso no autorizado para el contract_id solicitado"}` |
| `400` | El contrato no tiene habilitado este servicio | `{"msg": "Contrato no disponible para este servicio"}` |
| `400` | Se alcanzó el cupo del contrato | `{"msg": "Límite de validaciones alcanzado"}` |
| `401` | Token inválido o vencido | `{"detail": "Token invalid or expired"}` |
| `401` | El token no contiene identidad | `{"detail": "Token missing identity claim"}` |
| `403` | El token no está autorizado para esta operación | `{"detail": "This token is not authorized for this operation"}` |
| `403` | El `grant_type` del token no permite este endpoint | `{"detail": "Token grant type not authorized for this endpoint"}` |
| `403` | Origen no permitido para el token | `{"detail": "Origin not allowed for dashboard token"}` |
| `422` | Falta un campo obligatorio o tiene un tipo inválido | `{"detail": [...]}` con el detalle por campo |
| `500` | `tipo_documento` no es `CE`, `PPT` o `PEP`, o el servicio oficial no está disponible | `{"msg": "Error al procesar la consulta de migración"}` |
| `500` | Error interno | `{"msg": "Error interno al procesar la consulta"}` |
