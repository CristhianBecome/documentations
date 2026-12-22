# Mexico CURP validation

Endpoint to validate a Mexican CURP against official RENAPO records (Registro Nacional de Población). There are two response versions (**v1** and **v2**) with the same request; the response format and the handling of an invalid CURP change.

## Common auth {#common-auth}

**Required grant type:** `standalone:govchecks`

Request the token from **POST** [`/auth`](auth.md) with `"grant_type": "standalone:govchecks"` before calling these endpoints.

The contract must have CURP validation enabled (`can_mexican_curp`).

### Required headers

```http
Content-Type: application/json
Authorization: Bearer <your_jwt_token>
```

---

## Request (both routes) {#request}

```json
{
  "curp": "SAGN920221MDFNML01",
  "contract_id": 123
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `curp` | string | Yes | CURP to look up (normalized to uppercase) |
| `contract_id` | integer | Yes | Contract ID assigned to your integration |

### Expected CURP format

18 characters:

| Pos. | Content |
|------|---------|
| 1–4 | Letters |
| 5–10 | Digits (date `YYMMDD`) |
| 11 | Sex: `H`, `M`, or `X` |
| 12–13 | Valid federal entity (e.g. `DF`, `AS`, `NE`; Querétaro = `QO`) |
| 14–16 | Letters |
| 17 | Letter or digit |
| 18 | Digit |

### Example request (v1)

```bash
curl --location 'https://api.svi.becomedigital.net/api/v1/govchecks/mx/curp' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer <your_jwt_token>' \
--data '{
    "curp": "SAGN920221MDFNML01",
    "contract_id": 123
}'
```

### Example request (v2)

```bash
curl --location 'https://api.svi.becomedigital.net/api/v1/govchecks/mx/curp/v2' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer <your_jwt_token>' \
--data '{
    "curp": "SAGN920221MDFNML01",
    "contract_id": 123
}'
```

---

## POST `/govchecks/mx/curp` (v1)

### Responses

#### ✅ **200 — Successful lookup (CURP found)** {#v1-200-found}

```json
{
  "fechaNacimiento": "1992-02-21",
  "primerApellido": "...",
  "segundoApellido": "...",
  "nombres": "...",
  "sexo": "...",
  "claveEntidad": "...",
  "curp": "SAGN920221MDFNML01",
  "docProbatorio": "",
  "statusCurp": "V",
  "nacionalidad": "MEX",
  "datosDocProbatorio": {
    "tomo": "",
    "foja": "",
    "numActa": "",
    "libro": "",
    "claveMunicipioRegistro": "",
    "anioReg": "",
    "claveEntidadRegistro": ""
  }
}
```

#### ✅ **200 — CURP not found** {#v1-200-not-found}

Personal data is `null` (the submitted `curp` may be kept) and `statusCurp: "N"`.

#### **401 — Invalid or missing token** {#v1-401}

```json
{ "detail": "Token invalid or expired" }
```

#### **403 — Grant not authorized** {#v1-403-grant}

```json
{ "detail": "Token grant type not authorized for this endpoint" }
```

#### **403 — Contract without CURP validation** {#v1-403-contract}

```json
{ "msg": "este contrato no tiene habilitada la validación de CURP" }
```

#### **422 — Invalid body** {#v1-422}

Standard validation response (`detail` as an array) when a field is missing or the type is wrong.

#### **400 — Contract not found** {#v1-400-contract}

```json
{
  "msg": "el contrato ingresado no exite o no cuenta con los permisos para hacer esta consulta"
}
```

#### **400 — Invalid CURP format** {#v1-400-format}

```json
{
  "msg": "el CURP no tiene un formato válido",
  "invalid_curp": "ZANAHORIA",
  "reason": "length"
}
```

Possible `reason` values: `empty` | `length` | `pattern` | `date` | `sex` | `entity`

#### **400 — Internal error** {#v1-400-internal}

```json
{ "msg": "Internal server error" }
```

#### **500 — Service error** {#v1-500}

```json
{
  "fechaNacimiento": "",
  "primerApellido": "",
  "segundoApellido": "",
  "nombres": "",
  "sexo": "",
  "claveEntidad": "",
  "curp": "",
  "docProbatorio": "",
  "statusCurp": "N",
  "nacionalidad": "",
  "datosDocProbatorio": {
    "tomo": "",
    "foja": "",
    "numActa": "",
    "libro": "",
    "claveMunicipioRegistro": "",
    "anioReg": "",
    "claveEntidadRegistro": ""
  }
}
```

---

## POST `/govchecks/mx/curp/v2` (v2)

Same [authentication](#common-auth), grant type, and [body](#request) as v1.

### Responses

#### ✅ **200 — Successful lookup (CURP found)**

```json
{
  "adulto": true,
  "fechaNacimiento": "1992-02-21",
  "nombres": "...",
  "primerApellido": "...",
  "segundoApellido": "..."
}
```

`adulto` is `true` or `false` depending on legal age (≥18), or `null` if there is no valid date.

#### ✅ **200 — Not found or invalid format**

In v2, a CURP with an invalid format responds the same way as a not-found result: every field is `null`.

```json
{
  "adulto": null,
  "fechaNacimiento": null,
  "nombres": null,
  "primerApellido": null,
  "segundoApellido": null
}
```

#### **401 — Invalid or missing token**

Same as in [v1](#v1-401).

#### **403 — Grant not authorized**

Same as in [v1](#v1-403-grant).

#### **403 — Contract without CURP validation**

Same as in [v1](#v1-403-contract).

#### **422 — Invalid body**

Same as in [v1](#v1-422).

#### **400 — Contract not found**

```json
{
  "msg": "el contrato ingresado no existe o no cuenta con los permisos para hacer esta consulta"
}
```

#### **400 — Internal error**

Same as in [v1](#v1-400-internal).

#### **500 — Service error**

```json
{
  "adulto": null,
  "fechaNacimiento": null,
  "nombres": null,
  "primerApellido": null,
  "segundoApellido": null
}
```
