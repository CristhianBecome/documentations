# Autenticación JWT

Endpoint para obtener el token de acceso JWT requerido para consumir un recurso de la API. Debes indicar el `grant_type` correspondiente al endpoint que vas a llamar; el valor exacto se documenta en la página de cada recurso.

## POST `/auth`

### Headers requeridos

```http
Content-Type: application/json
```

### Parámetros del request

| Campo | Tipo | Obligatorio | Descripción |
|-------|------|-------------|-------------|
| `client_id` | string | Sí | Identificador del cliente proporcionado por Become Digital |
| `client_secret` | string | Sí | Secreto del cliente proporcionado por Become Digital |
| `grant_type` | string | Sí | Alcance del token según el recurso a consumir. Para esta API: `standalone:ani` |

```json
{
  "client_id": "tu_client_id",
  "client_secret": "tu_client_secret",
  "grant_type": "standalone:ani"
}
```

### Ejemplo de solicitud

```bash
curl --location 'https://api.svi.becomedigital.net/api/v1/auth' \
--header 'Content-Type: application/json' \
--data '{
    "client_id": "demo_client_123",
    "client_secret": "demo_secret_456_ABCDEFGH",
    "grant_type": "standalone:ani"
}'
```

### Respuestas de la API

#### **200 - Autenticación exitosa**
```json
{
  "access_token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9...",
  "exp": 1703123456,
  "iat": 1703119856
}
```

### Manejo de errores

#### **400 - Bad Request**

**Falta client_id:**
```json
{ "msg": "Missing client_id parameter" }
```

**Falta client_secret:**
```json
{ "msg": "Missing client_secret parameter" }
```

**grant_type vacío:**
```json
{ "msg": "grant_type must be a non-empty string" }
```

**grant_type con formato inválido:**
```json
{ "msg": "Invalid grant_type format: '<valor>'. Expected 'resource:action' (create, update, get), 'standalone:<service>', or 'secret:manage'" }
```

**grant_type desconocido:**
```json
{ "msg": "Unknown grant_type: '<valor>'" }
```

#### **401 - Unauthorized**

**Credenciales inválidas, cliente inexistente o reCAPTCHA inválido:**
```json
{ "msg": "Invalid login details" }
```

#### **403 - Forbidden**

**Credenciales inactivas:**
```json
{ "msg": "credential inactive" }
```

**El cliente no tiene asignado ese grant:**
```json
{ "msg": "grant_type not allowed for this client" }
```

#### **404 - Not Found**

**Empresa no encontrada:**
```json
{ "msg": "Company not found" }
```

#### **422 - Unprocessable Entity**

**La solicitud no es JSON válido o el body no se puede leer.** `msg` resume el primer error y `detail` trae la lista:

```json
{
  "msg": "body: Input should be a valid dictionary or object to extract fields from",
  "detail": [
    {
      "type": "model_attributes_type",
      "loc": ["body"],
      "msg": "Input should be a valid dictionary or object to extract fields from",
      "input": null
    }
  ]
}
```

#### **429 - Too Many Requests**

**Cuenta bloqueada por demasiados intentos fallidos:**
```json
{
  "error": "Cuenta temporalmente bloqueada",
  "message": "Demasiados intentos fallidos. Intenta nuevamente más tarde"
}
```

### Proceso de validación

1. **Validación de formato JSON** → 422 si la solicitud no es JSON válido
2. **Validación de parámetros** → 400 si faltan `client_id` o `client_secret`, o si `grant_type` viene vacío, con formato inválido o desconocido
3. **Rate limit** → 429 si la cuenta está bloqueada por intentos fallidos
4. **Validación de cliente** → 401 si el `client_id` no existe
5. **Validación de estado activo** → 403 si las credenciales están inactivas
6. **Validación de grant_type** → 403 si el cliente no tiene asignado `standalone:ani`
7. **Validación de empresa** → 404 si la empresa no existe
8. **Validación de contraseña** → 401 si el `client_secret` es incorrecto
9. **Autenticación exitosa** → 200 con token JWT acotado a `standalone:ani`

### Información importante

- El token JWT contiene información del cliente, empresa y el alcance (`grant_type`) autorizado
- Los campos `exp` e `iat` son timestamps Unix para fecha de expiración y emisión
- El `grant_type` válido y exigido para los endpoints de esta API es `standalone:ani`
- Solicita un token distinto para cada recurso; un token emitido para un `grant_type` no sirve para otro
- Guarda el `access_token` para incluirlo en las solicitudes al endpoint asociado a ese `grant_type`
- Si el `grant_type` solicitado no funciona o el token no autoriza la operación, notifica al equipo de soporte para habilitar la operación en el usuario solicitado
