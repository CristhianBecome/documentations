# Score telco — `telcoRisk`

`POST /api/v1/telcoRisk` evalúa el riesgo de un número móvil colombiano. Aplica cuatro pilares telco, cero o más pilares extra configurados en el contrato, y una política de tipo de línea (`politica_linea`) que puede sumar puntos por encima del techo del pilar 4.

El cliente no envía addons del proveedor: los fija el servidor.

## POST `/telcoRisk`

**Grant type requerido:** `standalone:telco`  
**Scope requerido:** `full_access`

Solicite el token en **POST** [`/auth`](auth.md) con `"grant_type": "standalone:telco"` antes de llamar a este endpoint. El JWT debe traer scope `full_access` y pertenecer a la misma compañía dueña del `contract_id`.

| Ítem | Valor |
|---|---|
| Método / path | `POST /api/v1/telcoRisk` |
| Auth | `Authorization: Bearer <access_token>` |
| Scope | `full_access` |
| Grant | `standalone:telco` |
| Content-Type | `application/json` |

### Headers requeridos

```http
Content-Type: application/json
Authorization: Bearer <tu_jwt_token>
```

## Prerrequisitos del contrato

Asegúrate de tener contratado el contrato con el servicio Score telco y con cupo disponible. Si el contrato no incluye el servicio o no tiene cupo, la API responde **403** y no evalúa el número.

Si el contrato tiene un pilar extra configurado, envía en el body el campo que Become te indicó. Ver [Pilares adicionales](pilares-extra.md).

## Body

### Solo cuatro pilares

Use este body cuando el contrato no tiene pilares extra.

```json
{
  "contract_id": 123,
  "phone_number": "3104646511",
  "phone_prefix": "57"
}
```

| Campo | Tipo | Requerido | Descripción |
|---|---|---|---|
| `contract_id` | int (JSON number) | Sí | Identificador del contrato. El string `"123"` responde **412** |
| `phone_number` | string | Sí | Número nacional o con prefijo. Vacío o ausente responde **412** |
| `phone_prefix` | string | No | Sin `+`. Default `57`. Si el número ya empieza por el prefijo, no se duplica |

### Con un pilar extra ya configurado

El nombre del campo es el del pilar extra configurado en el contrato. En este ejemplo, `fecha_actualizacion_crm`.

```json
{
  "contract_id": 123,
  "phone_number": "3003575697",
  "phone_prefix": "57",
  "fecha_actualizacion_crm": "2026-09-03"
}
```

Si ese pilar tiene `requerido: false`, se puede enviar la fecha en `null`:

```json
{
  "contract_id": 123,
  "phone_number": "3003575697",
  "phone_prefix": "57",
  "fecha_actualizacion_crm": null
}
```

### Con pilar de fecha requerido y pilar extra opcional

```json
{
  "contract_id": 123,
  "phone_number": "3104646511",
  "phone_prefix": "57",
  "fecha_actualizacion_crm": "2026-09-03",
  "fecha_apertura_producto": "2026-08-01"
}
```

Si el contrato exige `fecha_apertura_producto` y el campo no viene en el body, la API responde **412** y no evalúa el número.

### Campos que el contrato no configuró

Se ignoran para el score y no producen error:

```json
{
  "contract_id": 123,
  "phone_number": "3104646511",
  "phone_prefix": "57",
  "campo_inventado": "2026-01-01"
}
```

### Ejemplo de solicitud

```bash
curl --location 'https://api.svi.becomedigital.net/api/v1/telcoRisk' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer <tu_jwt_token>' \
--data '{
    "contract_id": 123,
    "phone_number": "3104646511",
    "phone_prefix": "57"
}'
```

## Respuesta 200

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
          "detalle": "Swap hace 598 días"
        },
        {
          "pilar": "Frecuencia de portabilidad",
          "peso": 25,
          "puntos": 10,
          "detalle": "2 portabilidades"
        },
        {
          "pilar": "Recencia de portabilidad",
          "peso": 15,
          "puntos": 0,
          "detalle": "Portación hace 1277 días"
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

`fecha_evaluacion` es `YYYY-MM-DD` en `America/Bogota`.

### Campos del ítem de `result`

| Campo | Tipo | Significado |
|---|---|---|
| `prefijo` | string | Prefijo país normalizado |
| `numero_telefonico` | string | Número nacional completo |
| `score_puntos` | int 0–100 | Score final (pilares + extras + política, capeado) |
| `nivel_riesgo` | string | `Bajo`, `Medio`, `Alto` o `Crítico` |
| `riesgo_identificado` | string | Etiquetas unidas con ` + `, o `Sin riesgo` |
| `recencia_eventos_telco` | string | Texto de recencia y eventos |
| `accion_recomendada` | string | Acción del tramo, o la de `politica_linea` cuando aplica |
| `linea_rechazada` | bool | `true` si la política de tipo de línea rechaza |
| `politica_linea` | object | Siempre presente. Ver [Política de tipo de línea](#politica-de-tipo-de-linea) |
| `desglose` | array | Pilares (los pesos suman 100), extras y, si hay que actuar, el bloque `Tipo de línea`. Ese bloque no es un quinto pilar: `peso` va en `null` |

### Tramos de nivel

El tramo se calcula sobre `score_puntos`.

| Score | `nivel_riesgo` | Acción por defecto del tramo |
|---|---|---|
| 80 o más | Crítico | Bloqueo Transaccional -> Acercarse a oficina |
| 50–79 | Alto | Bloqueo de Canal SMS + KYC Facial Biométrico |
| 30–49 | Medio | Step-Up Authentication via App Token / Push |
| Menos de 30 | Bajo | Monitoreo Pasivo / Allow (Flujo Sin Fricción) |

Si `politica_linea.atender` es `true` y la política trae `accion`, ese texto reemplaza la acción del tramo. Ocurre, por ejemplo, con línea fija o con rechazo.

## Política de tipo de línea

`politica_linea` siempre viene en `result`. Revise `atender` y `linea_rechazada` aunque el score de los pilares sea Bajo.

`politica_linea` y el bloque `Tipo de línea` del `desglose` son la misma política, en dos formas. No son dos reglas distintas y el bloque no es un quinto pilar. El pilar 4 (`Patrones ocultos`) sigue siendo solo boomerang y swap silencioso. Los pesos 45 / 25 / 15 / 15 no se redistribuyen por el tipo de línea.

| | `politica_linea` | Bloque `Tipo de línea` en `desglose` |
|---|---|---|
| Rol | Decisión operativa para el cliente | Auditoría del plus al score |
| Presencia | Siempre, también en `MOBILE` | Solo si hay que actuar (`atender`, puntos mayores que 0 o rechazo) |
| ¿Es un quinto pilar? | No | No. `peso` es `null` |

| Campo | Tipo | Significado |
|---|---|---|
| `code` | string | Código del tipo resuelto. Si hay más de un match, gana el más severo |
| `description` | string | Descripción del tipo resuelto |
| `modo` | string | `permitir`, `penalizar`, `forzar_nivel` o `rechazar` |
| `puntos` | int | Puntos que suma al score. `0` en `MOBILE` |
| `nivel_minimo` | string | Piso de nivel |
| `atender` | bool | Hay una política que el cliente debe considerar |
| `accion` | string o `null` | Texto operativo. `null` en `MOBILE` |

| description | puntos | nivel_minimo | modo | atender típico |
|---|---|---|---|---|
| MOBILE | 0 | Bajo | permitir | false |
| PERSONAL | 5 | Bajo | penalizar | true |
| PREPAID | 5 | Bajo | penalizar | true |
| FIXED_LINE | 50 | Alto | forzar_nivel | true (`linea_rechazada` sigue en false) |
| OTHER / UNKNOWN | 100 | Crítico | rechazar | true |
| VOIP | 100 | Crítico | rechazar | true |
| TOLL_FREE | 100 | Crítico | rechazar | true |
| PAGER | 100 | Crítico | rechazar | true |
| PAYPHONE | 100 | Crítico | rechazar | true |
| RESTRICTED | 100 | Crítico | rechazar | true |
| VOICEMAIL | 100 | Crítico | rechazar | true |
| INVALID | 100 | Crítico | rechazar | true |

### Ejemplo 200 — línea INVALID

El HTTP sigue siendo **200**: la evaluación ya se ejecutó. El cliente no debe enviar SMS ni OTP.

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

### Ejemplo 200 — línea FIXED_LINE

Bloquea el canal y no es un rechazo duro: `linea_rechazada` queda en `false`.

```json
{
  "score_puntos": 50,
  "nivel_riesgo": "Alto",
  "linea_rechazada": false,
  "politica_linea": {
    "code": "1",
    "description": "FIXED_LINE",
    "modo": "forzar_nivel",
    "puntos": 50,
    "nivel_minimo": "Alto",
    "atender": true,
    "accion": "Bloquear por tipo de línea no permitida"
  }
}
```

## Códigos de estado

| Status | Cuándo | Body | Consume cupo |
|---|---|---|---|
| **200** | Evaluación lista. Incluye rechazo por tipo de línea y timeout del proveedor (los pilares quedan al máximo y el nivel es Crítico) | `{ fecha_evaluacion, result }` | Sí |
| **401** | Sin token o token inválido | Error de autenticación | No |
| **403** | Contrato de otra compañía, servicio no habilitado o cupo agotado (`count` igual a `max`) | `{ "msg": "..." }` | No |
| **412** | Body incompleto, `contract_id` no es entero, o falta un campo de pilar extra requerido | `{ "msg": "..." }` | No |
| **500** | Body `null` o error no controlado | `{ "msg": "Ocurrió un error inesperado" }` | No, si falla antes de aceptar la evaluación |

Un **200** con timeout del proveedor deja registro y sí incrementa el cupo. Trátelo como riesgo máximo, no como un error para reintentar sin revisar.

### Mensajes de referencia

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

El último mensaje usa el nombre del campo requerido por el contrato. `fecha_apertura_producto` es el ejemplo.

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

## Errores y riesgo alto

| Situación | HTTP | Interpretación |
|---|---|---|
| Cupo o contrato | 403 | No hay evaluación. Corrija el contrato con Become |
| Campo requerido faltante | 412 | No hay evaluación. Complete el body |
| VOIP, INVALID o numeración 01-800 | **200** y `linea_rechazada: true` | Rechace el canal SMS/OTP |
| FIXED_LINE | **200**, nivel Alto y `atender: true` | Bloquee por tipo de línea. No es `linea_rechazada` |
| Timeout del proveedor | **200** y pilares al máximo (Crítico) | Fallo de proveedor tratado como riesgo máximo. Queda registro y sube el cupo |

## Guía rápida

1. Obtenga el token con grant `standalone:telco` y scope `full_access` en [Autenticación JWT](auth.md).
2. Asegúrate de tener contratado el contrato con el servicio y con cupo.
3. Si necesitas un pilar extra configurado, envía la [solicitud de pilar adicional](pilares-extra.md). No asumas que el campo existe en el body hasta que Become confirme la carga.
4. Llame `POST /api/v1/telcoRisk` con los campos acordados.
5. Lea siempre `score_puntos`, `nivel_riesgo`, `accion_recomendada`, `linea_rechazada`, `politica_linea.atender` y `desglose`.
6. No reintente un 200 con `linea_rechazada: true` como si fuera un error transitorio: es una decisión de riesgo.
