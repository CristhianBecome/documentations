# Phone Trust

`POST /api/v1/telcoRisk` evaluates the risk of a Colombian mobile number. It applies four telco pillars, zero or more extra pillars configured on the contract, and a line-type policy (`politica_linea`) that can add points above the cap of pillar 4.

The client does not send provider addons. The server sets them.

## POST `/telcoRisk`

**Required grant type:** `standalone:telco`  
**Required scope:** `full_access`

Request the token with **POST** [`/auth`](auth.md) and `"grant_type": "standalone:telco"` before calling this endpoint. The JWT must include scope `full_access` and belong to the same company that owns the `contract_id`.

| Item | Value |
|---|---|
| Method / path | `POST /api/v1/telcoRisk` |
| Auth | `Authorization: Bearer <access_token>` |
| Scope | `full_access` |
| Grant | `standalone:telco` |
| Content-Type | `application/json` |

### Required headers

```http
Content-Type: application/json
Authorization: Bearer <your_jwt_token>
```

## Contract prerequisites

Each query uses the contract's telco-risk quota and its saved configuration. If the contract does not include the service or has no quota left, the API returns **403** and does not evaluate the number.

If the contract has a configured extra pillar, send the field Become gave you in the body. See [Extra pillars](pilares-extra.md).

## Body

### Four pillars only

Use this body when the contract has no extra pillars.

```json
{
  "contract_id": 123,
  "phone_number": "3104646511",
  "phone_prefix": "57"
}
```

| Field | Type | Required | Description |
|---|---|---|---|
| `contract_id` | int (JSON number) | Yes | Contract identifier. The string `"123"` returns **412** |
| `phone_number` | string | Yes | National number or number with prefix. Empty or missing returns **412** |
| `phone_prefix` | string | No | Without `+`. Default `57`. If the number already starts with the prefix, it is not duplicated |

### With a configured extra pillar

The field name is the one configured on the extra pillar. In this example, `fecha_actualizacion_crm`.

```json
{
  "contract_id": 123,
  "phone_number": "3003575697",
  "phone_prefix": "57",
  "fecha_actualizacion_crm": "2026-09-03"
}
```

If that pillar has `requerido: false`, the date can be `null`:

```json
{
  "contract_id": 123,
  "phone_number": "3003575697",
  "phone_prefix": "57",
  "fecha_actualizacion_crm": null
}
```

### Required date pillar and optional extra pillar

```json
{
  "contract_id": 123,
  "phone_number": "3104646511",
  "phone_prefix": "57",
  "fecha_actualizacion_crm": "2026-09-03",
  "fecha_apertura_producto": "2026-08-01"
}
```

If the contract requires `fecha_apertura_producto` and the body omits it, the API returns **412** and does not evaluate the number.

### Fields the contract did not configure

They are ignored for the score and do not fail the request:

```json
{
  "contract_id": 123,
  "phone_number": "3104646511",
  "phone_prefix": "57",
  "campo_inventado": "2026-01-01"
}
```

### Example request

```bash
curl --location 'https://api.svi.becomedigital.net/api/v1/telcoRisk' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer <your_jwt_token>' \
--data '{
    "contract_id": 123,
    "phone_number": "3104646511",
    "phone_prefix": "57"
}'
```

## 200 response

```json
{
  "fecha_evaluacion": "2026-11-26",
  "result": [
    {
      "prefijo": "57",
      "numero_telefonico": "3104646511",
      "score_puntos": 17,
      "nivel_riesgo": "Bajo",
      "riesgo_identificado": "Portabilidad + Patrón Oculto",
      "recencia_eventos_telco": "Swap hace 598 días · 2 portab.",
      "accion_recomendada": "Monitoreo Pasivo / Allow (Flujo Sin Fricción)",
      "linea_rechazada": false,
      "politica_linea": {
        "code": "2",
        "description": "MOBILE",
        "modo": "permitir",
        "puntos": 0,
        "nivel_minimo": "Bajo",
        "atender": false,
        "accion": null
      },
      "desglose": [
        {
          "pilar": "Recencia SIM Swap",
          "peso": 45,
          "puntos": 0,
          "detalle": "Swap hace 598 días",
          "fecha": "2025-04-05"
        },
        {
          "pilar": "Frecuencia de portabilidad",
          "peso": 25,
          "puntos": 10,
          "detalle": "2 portabilidades",
          "operador_actual": "Claro",
          "operador_anterior": "Movistar"
        },
        {
          "pilar": "Recencia de portabilidad",
          "peso": 15,
          "puntos": 0,
          "detalle": "Portación hace 1277 días",
          "fecha": "2023-05-28",
          "operador_actual": "Claro",
          "operador_anterior": "Movistar"
        },
        {
          "pilar": "Patrones ocultos",
          "peso": 15,
          "puntos": 7,
          "detalle": "Efecto Boomerang",
          "patrones": [
            { "nombre": "Efecto Boomerang", "puntos": 7, "disparo": true },
            { "nombre": "SIM Swap silencioso", "puntos": 0, "disparo": false }
          ]
        }
      ]
    }
  ]
}
```

`fecha_evaluacion` is `YYYY-MM-DD` in `America/Bogota`.

### Fields on each `result` item

| Field | Type | Meaning |
|---|---|---|
| `prefijo` | string | Country prefix |
| `numero_telefonico` | string | National number |
| `score_puntos` | int 0–100 | Sum of what each factor contributed, plus line-type points when they apply |
| `nivel_riesgo` | string | `Bajo`, `Medio`, `Alto`, or `Crítico`. It comes from the points and the levels saved on the contract |
| `riesgo_identificado` | string | Factors that added points, joined with ` + `, or `Sin riesgo` |
| `recencia_eventos_telco` | string | Age of SIM and operator changes. For example `1 portab.` or `Swap hace 598 días · 2 portab.` |
| `accion_recomendada` | string | What to do at that level, using the text saved on the contract. If the line type has its own action, that text is returned |
| `linea_rechazada` | bool | `true` for lines that are not accepted, such as VoIP, invalid numbers, fixed lines, or 01-800 numbering. The score is still returned |
| `politica_linea` | object | Line type. Always present. See [Line type policy](#line-type-policy) |
| `desglose` | array | One item per factor. Factor weights sum to 100. If the line type adds points, the array ends with a `Tipo de línea` block and its `peso` is `null` |

Each `desglose` item has `pilar`, `peso`, `puntos`, and `detalle`. `peso` is the maximum that factor can add; `puntos` is what it added. `fecha`, `operador_actual`, and `operador_anterior` appear when the number had a SIM or operator change. If there was no SIM change, `detalle` can be `Sin SIM Swap` and `fecha` is omitted. `Patrones ocultos` always lists `Efecto Boomerang` and `SIM Swap silencioso`; when neither applies, `detalle` is `Sin patrones` and `disparo` is `false`.

### Risk bands

The level comes from `score_puntos` and the levels saved on the contract. Defaults:

| Points up to | `nivel_riesgo` | Default action |
|---|---|---|
| 29 | Bajo | Monitoreo Pasivo / Allow (Flujo Sin Fricción) |
| 49 | Medio | Step-Up Authentication via App Token / Push |
| 79 | Alto | Bloqueo de Canal SMS + KYC Facial Biométrico |
| 100 | Crítico | Bloqueo Transaccional -> Acercarse a oficina |

The line type can raise the level. A rejected line stays at Crítico. `accion_recomendada` is the contract text for that level. If `politica_linea.accion` has text, that action is returned.

## Line type policy

`politica_linea` is always present in `result`. Check `atender` and `linea_rechazada` even when the pillar score is Bajo.

`politica_linea` and the `Tipo de línea` block in `desglose` are the same policy in two shapes. They are not two different rules, and the block is not a fifth pillar. Pillar 4 (`Patrones ocultos`) stays limited to the boomerang pattern and the silent swap. The 45 / 25 / 15 / 15 weights are not redistributed because of line type.

| | `politica_linea` | `Tipo de línea` block in `desglose` |
|---|---|---|
| Role | Operational decision for the client | Audit of the points added to the score |
| Presence | Always, including `MOBILE` | Only when the client must act (`atender`, points greater than 0, or rejection) |
| Fifth pillar? | No | No. `peso` is `null` |

| Field | Type | Meaning |
|---|---|---|
| `code` | string | Resolved type code. If more than one matches, the most severe wins |
| `description` | string | Resolved type description |
| `modo` | string | `permitir`, `penalizar`, or `rechazar` |
| `puntos` | int | Points added to the score. `0` for `MOBILE` |
| `nivel_minimo` | string | Minimum level |
| `atender` | bool | There is a policy the client must consider |
| `accion` | string or `null` | Operational text. `null` for `MOBILE` |

| description | puntos | nivel_minimo | modo | typical atender |
|---|---|---|---|---|
| MOBILE | 0 | Bajo | permitir | false |
| PERSONAL | 5 | Bajo | penalizar | true |
| PREPAID | 5 | Bajo | penalizar | true |
| FIXED_LINE | 100 | Crítico | rechazar | true |
| OTHER / UNKNOWN | 100 | Crítico | rechazar | true |
| VOIP | 100 | Crítico | rechazar | true |
| TOLL_FREE | 100 | Crítico | rechazar | true |
| PAGER | 100 | Crítico | rechazar | true |
| PAYPHONE | 100 | Crítico | rechazar | true |
| RESTRICTED | 100 | Crítico | rechazar | true |
| VOICEMAIL | 100 | Crítico | rechazar | true |
| INVALID | 100 | Crítico | rechazar | true |

### Example 200 — INVALID line

HTTP stays **200**: the evaluation already ran. The client must not send SMS or OTP.

```json
{
  "contract_id": 123,
  "phone_number": "01800400400",
  "phone_prefix": "57"
}
```

```json
{
  "fecha_evaluacion": "2026-11-26",
  "result": [
    {
      "prefijo": "57",
      "numero_telefonico": "01800400400",
      "score_puntos": 100,
      "nivel_riesgo": "Crítico",
      "riesgo_identificado": "Tipo de línea",
      "accion_recomendada": "Rechazar numeración inexistente o inválida",
      "linea_rechazada": true,
      "politica_linea": {
        "code": "7",
        "description": "INVALID",
        "modo": "rechazar",
        "puntos": 100,
        "nivel_minimo": "Crítico",
        "atender": true,
        "accion": "Rechazar numeración inexistente o inválida"
      }
    }
  ]
}
```

### Example 200 — FIXED_LINE

The score is still returned. `linea_rechazada` is `true` and the level is Crítico.

```json
{
  "score_puntos": 100,
  "nivel_riesgo": "Crítico",
  "linea_rechazada": true,
  "politica_linea": {
    "code": "1",
    "description": "FIXED_LINE",
    "modo": "rechazar",
    "puntos": 100,
    "nivel_minimo": "Crítico",
    "atender": true,
    "accion": "Rechazar número de inmediato / Bloquear por tipo de línea no permitida"
  }
}
```

## Status codes

| Status | When | Body | Consumes quota |
|---|---|---|---|
| **200** | Evaluation is ready. Includes line-type rejection and provider timeout (pillars are set to the maximum and the level is Crítico) | `{ fecha_evaluacion, result }` | Yes |
| **401** | Missing or invalid token | Authentication error | No |
| **403** | Contract belongs to another company, the service is not enabled, or the quota is exhausted (`count` equals `max`) | `{ "msg": "..." }` | No |
| **412** | Incomplete body, `contract_id` is not an integer, or a required extra-pillar field is missing | `{ "msg": "..." }` | No |
| **500** | Body is `null` or an unhandled error occurred | `{ "msg": "Ocurrió un error inesperado" }` | No, if it fails before the evaluation is accepted |

A **200** caused by a provider timeout is stored and does consume quota. Treat it as maximum risk, not as an error to retry without review.

### Reference messages

The API returns these messages in Spanish.

**412**

```json
{ "msg": "debes indicar numero de telefono a consultar" }
```

```json
{ "msg": "debes indicar contract_id asociado" }
```

```json
{ "msg": "contract_id debe ser un entero" }
```

```json
{ "msg": "debes indicar fecha_apertura_producto" }
```

The last message uses the field name required by the contract. `fecha_apertura_producto` is the example.

**403**

```json
{ "msg": "No se encontro el contrato para la compañia especificada" }
```

```json
{ "msg": "El contrato no contiene este servicio" }
```

```json
{ "msg": "maximo de valicaciones permitidas alcanzada" }
```

**500**

```json
{ "msg": "Ocurrió un error inesperado" }
```

## Errors and high risk

| Situation | HTTP | How to read it |
|---|---|---|
| Quota or contract | 403 | There is no evaluation. Fix the contract with Become |
| Missing required field | 412 | There is no evaluation. Complete the body |
| VoIP, fixed line, INVALID, or 01-800 numbering | **200** and `linea_rechazada: true` | Reject the channel. The score is still in the response |
| Provider timeout | **200** and pillars at the maximum (Crítico) | A provider failure treated as maximum risk. A record is stored and quota increases |

## Quick guide

1. Get a token with grant `standalone:telco` and scope `full_access` from [JWT authentication](auth.md).
2. Make sure the contract is contracted for the service and still has quota.
3. If you need a configured extra pillar, send the [extra pillar request](pilares-extra.md). Do not assume the field exists in the body until Become confirms it is loaded.
4. Call `POST /api/v1/telcoRisk` with the agreed fields.
5. Always read `score_puntos`, `nivel_riesgo`, `accion_recomendada`, `linea_rechazada`, `politica_linea.atender`, and `desglose`.
6. Do not retry a 200 with `linea_rechazada: true` as if it were a transient error. It is a risk decision.
