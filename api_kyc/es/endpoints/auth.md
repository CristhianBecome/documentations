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
| `grant_type` | string | Sí | Alcance del token según el recurso a consumir. Consulta la documentación del endpoint destino |

```json
{
  "client_id": "tu_client_id",
  "client_secret": "tu_client_secret",
  "grant_type": "<grant_type_del_recurso>"
}
```

### Ejemplo de solicitud

```bash
curl --location 'https://api.svi.becomedigital.net/api/v1/auth' \
--header 'Content-Type: application/json' \
--data '{
    "client_id": "demo_client_123",
    "client_secret": "demo_secret_456_ABCDEFGH",
    "grant_type": "<grant_type_del_recurso>"
}'
```

### Respuestas de la API

#### ✅ **200 - Autenticación exitosa**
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

**Formato de grant_type inválido:**
```json
{ "msg": "Invalid grant_type format: '<grant_type>'" }
```

**grant_type no reconocido:**
```json
{ "msg": "Unknown grant_type: '<grant_type>'" }
```

#### **401 - Unauthorized**

**Credenciales inválidas:**
```json
{ "msg": "Invalid login details" }
```

#### **403 - Forbidden**

**Credenciales inactivas:**
```json
{ "msg": "credential inactive" }
```

**grant_type no permitido para el cliente:**
```json
{ "msg": "grant_type not allowed for this client" }
```

#### **404 - Not Found**

**Empresa no encontrada:**
```json
{ "msg": "Company not found" }
```

#### **429 - Too Many Requests**

**Cuenta bloqueada por intentos fallidos:**
```json
{
  "error": "Cuenta temporalmente bloqueada",
  "message": "Demasiados intentos fallidos. Intenta nuevamente más tarde"
}
```

### Proceso de validación

La API sigue este flujo de validación:

1. **Validación de parámetros** → Error 400 si faltan `client_id` o `client_secret`
2. **Validación de grant_type** → Error 400 si el `grant_type` está vacío, tiene formato inválido o no es reconocido. En la integración KYC el `grant_type` es obligatorio
3. **Validación de cliente** → Error 401 si el client_id no existe
4. **Validación de estado activo** → Error 403 si las credenciales están inactivas
5. **Validación de permiso** → Error 403 si el `grant_type` no está habilitado para el cliente
6. **Validación de empresa** → Error 404 si la empresa no existe
7. **Validación de contraseña** → Error 401 si el client_secret es incorrecto
8. **Autenticación exitosa** → Respuesta 200 con token JWT acotado al `grant_type` solicitado

### Información importante

- El token JWT contiene información del cliente, empresa y el alcance (`grant_type`) autorizado
- Los campos `exp` e `iat` son timestamps Unix para fecha de expiración y emisión
- El `grant_type` válido para cada recurso se indica en la documentación de ese endpoint
- Solicita un token distinto para cada recurso; un token emitido para un `grant_type` no sirve para otro
- Guarda el `access_token` para incluirlo en las solicitudes al endpoint asociado a ese `grant_type`
- Si el `grant_type` solicitado no funciona o el token no autoriza la operación, notifica al equipo de soporte para habilitar la operación en el usuario solicitado
