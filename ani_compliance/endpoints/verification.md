# Verificación ANI Compliance

Endpoint principal para verificar la identidad de una persona consultando los registros oficiales de la Registraduría Nacional del Estado Civil de Colombia.

## POST `/aniCompliance`

**Grant type requerido:** `standalone:ani`

Solicite el token en **POST** [`/auth`](auth.md) con `"grant_type": "standalone:ani"` antes de llamar a este endpoint.

Hace falta un Bearer con scope `full_access` y `grant_type` `standalone:ani`.

### Headers requeridos

```http
Content-Type: application/json
Authorization: Bearer <tu_jwt_token>
```

### Parámetros del Request

```json
{
  "document_number": "12345678",
  "contract_id": 100,
  "departamentoExpedicion": "VALLE",
  "fechaExpedicion": "15/03/1990",
  "municipioExpedicion": "CALI",
  "primerApellido": "GARCIA",
  "segundoNombre": "MARIA",
  "primerNombre": "JUAN",
  "segundoApellido": "LOPEZ"
}
```

### Descripción de parámetros

| Campo | Tipo | Requerido | Descripción |
|-------|------|-----------|-------------|
| `document_number` | string | Sí | Número de cédula de ciudadanía. Un número JSON se convierte a string. `null` responde 422. |
| `contract_id` | integer | Sí | ID del contrato asignado. Texto, decimal o `null` responden 422. |
| `departamentoExpedicion` | string o null | Sí | Departamento donde se expidió la cédula. La llave es obligatoria; el valor puede ser `null`. |
| `fechaExpedicion` | string o null | Sí | Fecha de expedición. Formato recomendado `DD/MM/YYYY`. La llave es obligatoria; el valor puede ser `null`. |
| `municipioExpedicion` | string o null | Sí | Municipio donde se expidió la cédula. La llave es obligatoria; el valor puede ser `null`. |
| `primerApellido` | string o null | Sí | Primer apellido registrado. La llave es obligatoria; el valor puede ser `null`. |
| `segundoNombre` | string o null | Sí | Segundo nombre registrado. La llave es obligatoria; el valor puede ser `null` si la persona no tiene segundo nombre. |
| `primerNombre` | string o null | Sí | Primer nombre registrado. La llave es obligatoria; el valor puede ser `null`. |
| `segundoApellido` | string o null | Sí | Segundo apellido registrado. La llave es obligatoria; el valor puede ser `null` si la persona no tiene segundo apellido. |

El contrato debe tener habilitada la consulta standalone de Registraduría (`can_registraduria_co_standalone`) y usar proveedor ANI.

### Ejemplo de request

```bash
curl --location 'https://api.svi.becomedigital.net/api/v1/aniCompliance' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer tu_jwt_token_aqui' \
--data '{
    "document_number": "12345678",
    "contract_id": 100,
    "departamentoExpedicion": "VALLE",
    "fechaExpedicion": "15/03/1990",
    "municipioExpedicion": "CALI",
    "primerApellido": "GARCIA",
    "segundoNombre": "MARIA",
    "primerNombre": "JUAN",
    "segundoApellido": "LOPEZ"
}'
```

### Respuestas de la API

Un HTTP 200 puede ser una comparación, un error de contrato o un aviso de mantenimiento. Distinga el caso por el cuerpo.

#### **200 - Comparación**

Cada campo de comparación es `true` si coincide con el registro oficial y `false` si no coincide. Un 200 de comparación no implica que la cédula esté vigente: lea `nuip_status_code`.

```json
{
  "departamentoExpedicion": true,
  "fechaExpedicion": false,
  "municipioExpedicion": true,
  "primerApellido": true,
  "segundoNombre": true,
  "primerNombre": true,
  "segundoApellido": true,
  "nuip_status": "VIGENTE",
  "nuip_status_code": "0"
}
```

Si el registro llega sin estado usable, la API igual compara los campos y responde 200 con `nuip_status` `"ESTADO NO DEFINIDO"` y `nuip_status_code` en `null`.

#### **200 - Error de contrato**

Estos resultados salen en 200. El cuerpo es solo `msg`.

**El contrato no existe para la compañía del token:**

```json
{ "msg": "No se encontro el contrato" }
```

**El token no puede usar ese `contract_id`:**

```json
{ "msg": "Acceso no autorizado para el contract_id solicitado" }
```

**El contrato no tiene habilitada esta consulta:**

```json
{ "msg": "Contrato no disponible para este servicio" }
```

**Se alcanzó el máximo de validaciones:**

```json
{ "msg": "Límite de validaciones alcanzado" }
```

#### **200 - Mantenimiento o sin datos de cédula**

Cuando ANI está en mantenimiento, no entrega `datosCedulas`, hay timeout o la consulta no obtiene un registro usable, la API responde 200 con este cuerpo:

```json
{
  "estadoConsulta": {
    "numeroControl": "0",
    "codError": "016",
    "descripcionError": "El sistema se encuentra en mantenimiento. Esta consulta no será registrada en el sistema.",
    "fechaHoraConsulta": "YYYY-MM-DD HH:MM:SS"
  },
  "datosCedulas": null,
  "msg": "No se pudo obtener información del documento"
}
```

### Manejo de errores

#### **401 - Unauthorized**

Cuando falta el token o el JWT es inválido, la respuesta incluye `WWW-Authenticate: Bearer`.

**Sin Bearer:**

```json
{ "msg": "Not authenticated" }
```

**Token inválido o vencido:**

```json
{ "msg": "Token invalid or expired" }
```

**El token no trae el claim de identidad:**

```json
{ "msg": "Token missing identity claim" }
```

#### **403 - Forbidden**

**Scope distinto de `full_access`:**

```json
{ "msg": "This token is not authorized for this operation" }
```

**El `grant_type` no es `standalone:ani`:**

```json
{ "msg": "Token grant type not authorized for this endpoint" }
```

#### **412 - Precondition Failed**

El contrato no incluye este servicio (el proveedor de Registraduría no es ANI):

```json
{ "msg": "El contrato no contiene este servicio" }
```

#### **422 - Unprocessable Entity**

Si falta una llave requerida, `document_number` es `null` o `contract_id` no es entero, la respuesta es 422. `msg` cita el primer error. Si hay más, van todos en `detail`. `input` repite el JSON enviado.

```json
{
  "msg": "body → document_number: Field required",
  "detail": [
    {
      "type": "missing",
      "loc": ["body", "document_number"],
      "msg": "Field required",
      "input": {},
      "url": "https://errors.pydantic.dev/2.14/v/missing"
    },
    {
      "type": "missing",
      "loc": ["body", "contract_id"],
      "msg": "Field required",
      "input": {},
      "url": "https://errors.pydantic.dev/2.14/v/missing"
    }
  ]
}
```

#### **500 - Internal Server Error**

```json
{ "msg": "Ocurrió un error inesperado" }
```

### Proceso de validación

1. **Token** — 401 si falta el Bearer, el token es inválido, venció o no trae el claim de identidad. 403 si el scope no es `full_access` o el `grant_type` no es `standalone:ani`.
2. **Schema del body** — 422 si falta una llave requerida o un tipo no es válido.
3. **Contrato** — 200 con `msg` si no existe, el token no puede usarlo, no tiene la consulta habilitada o llegó al límite.
4. **Proveedor** — 412 si el contrato no contiene este servicio.
5. **Consulta** — 200 de mantenimiento si no hay datos de cédula usables; 200 de comparación si hay registro.
6. **Error no capturado** — 500.

Una comparación exitosa incrementa el cupo del contrato. Un 200 de error de contrato o de mantenimiento no lo incrementa.

### Interpretación de la respuesta

La respuesta de comparación incluye un booleano por cada dato enviado:

- `departamentoExpedicion` - Indica si el departamento de expedición coincide
- `fechaExpedicion` - Indica si la fecha de expedición coincide
- `municipioExpedicion` - Indica si el municipio de expedición coincide
- `primerApellido` - Indica si el primer apellido coincide
- `segundoNombre` - Indica si el segundo nombre coincide
- `primerNombre` - Indica si el primer nombre coincide
- `segundoApellido` - Indica si el segundo apellido coincide
- `nuip_status` - Estado de la cédula en mayúsculas (ej: `"VIGENTE"`, `"CANCELADA POR MUERTE"`, `"ESTADO NO DEFINIDO"`)
- `nuip_status_code` - Código del estado de la cédula, como string (ej: `"0"`, `"21"`). Puede ser `null`

La comparación ignora mayúsculas y colapsa espacios. Las fechas se normalizan a `DD/MM/YYYY`; también se aceptan `YYYY-MM-DD`, `YYYY/MM/DD`, `DD-MM-YYYY` y `YYYY-MM-DD HH:MM:SS`. Si ambos lados vienen vacíos o `null`, el campo queda `true`.

`document_number` se usa para consultar el registro. La respuesta de comparación no incluye ese campo.

Un **200 con solo `msg`** es un resultado de contrato. Un **200 con `codError` `"016"`** es mantenimiento o falta de datos de cédula.

### Estados de cédula de ciudadanía

El campo `nuip_status_code` retorna el código del estado actual de la cédula en los registros oficiales de la Registraduría Nacional. `nuip_status` amplía el significado en mayúsculas.

| **Código** | **Descripción del estado** |
|------------|----------------------------|
| 0 | Vigente |
| 1 | Vigente |
| 12 | Vigente con Pérdida o Suspensión de los Derechos Políticos |
| 14 | Vigente con Interdicción Judicial |
| 21 | Cancelada por Muerte |
| 22 | Cancelada por Doble Cedulación |
| 23 | Cancelada por Suplantación |
| 24 | Cancelada por Menoría de Edad |
| 25 | Cancelada por Extranjería |
| 26 | Cancelada por Mala Elaboración |
| 27 | Cancelada con reasignación de cupo numérico |
| 28 | Cancelada por Extranjería sin Carta de Naturaleza |
| 51 | Cancelada por Muerte Facultad Ley 1365 2009 |
| 52 | Cancelada por Intento de Doble Cedulación NO Expedida |
| 53 | Cancelada por Falsa Identidad |
| 54 | Cancelada por Menoría de Edad NO Expedida |
| 55 | Cancelada por Extranjería NO Expedida |
| 56 | Cancelada por Mala Elaboración No Expedida |
| 88 | Pendiente Solicitud en Reproceso |
| 99 | Pendiente por estar en Proceso de Expedición |

Un código fuera de esta tabla produce `nuip_status` `"ESTADO NO DEFINIDO"`.

### Clasificación de estados

**Estados válidos y vigentes:** Códigos 0, 1, 12, 14
- La cédula está vigente y puede ser utilizada para identificación

**Estados cancelados:** Códigos 21-28, 51-56
- La cédula ha sido cancelada por diferentes motivos y no es válida

**Estados pendientes:** Códigos 88, 99
- La cédula está en proceso de expedición o reproceso
