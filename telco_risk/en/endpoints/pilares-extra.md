# Extra pillars

The integrator does not write the contract configuration. They request it from Become (customer success, implementation, or support). Become loads the JSON into `telco_risk_pilar_extra`.

Until Become confirms the load, do not send that field on [`POST /telcoRisk`](telco-risk.md). If the contract requires it and it is missing, the API returns **412**.

## What the request must include

1. `contract_id` and company.
2. Pillar type: `cruzado_telco` (a business date compared with telco events) and/or `fecha` (how old a field is compared with today).
3. Name shown in the breakdown (`nombre`).
4. Pillar weight, from 1 to 96. The sum of extras cannot leave a telco pillar at 0.
5. Name of the field that will go in the body (`campo`, snake_case).
6. Whether the field is required on every request (`requerido`).
7. Scoring rules, as a table or as JSON.
8. Desired activation date and environment. Activate in testing first.

## How it is stored

`telco_risk_pilar_extra` is an array. It is not the public API body. Evaluation order is every `cruzado_telco` first, then every `fecha`. When weights are added, the four telco pillars are redistributed so the caps still sum to 100.

### Configured extra pillar only

```json
[
  {
    "nombre": "Pilar extra",
    "peso": 30,
    "piso": -10,
    "campo": "fecha_actualizacion_crm",
    "requerido": false,
    "tipo": "cruzado_telco",
    "reglas": [
      {
        "id": "doble_evento_posterior",
        "puntos": 30,
        "cuando": [
          { "fecha_actualizacion_crm": "not_null" },
          { "sim_swap.swap_date": { "despues_de": "fecha_actualizacion_crm" } },
          { "porting_history.port_date": { "despues_de": "fecha_actualizacion_crm" } }
        ]
      },
      {
        "id": "sim_swap_posterior",
        "puntos": 20,
        "cuando": [
          { "fecha_actualizacion_crm": "not_null" },
          { "sim_swap.swap_date": { "despues_de": "fecha_actualizacion_crm" } }
        ]
      },
      {
        "id": "portabilidad_posterior",
        "puntos": 10,
        "cuando": [
          { "fecha_actualizacion_crm": "not_null" },
          { "porting_history.port_date": { "despues_de": "fecha_actualizacion_crm" } }
        ]
      },
      {
        "id": "actualizacion_sospechosa_post_swap",
        "puntos": 8,
        "cuando": [
          { "fecha_actualizacion_crm": "not_null" },
          { "sim_swap.swap_date": "existe" },
          {
            "fecha_actualizacion_crm": {
              "dias_despues_de": "sim_swap.swap_date",
              "min": 0,
              "max": 30
            }
          }
        ]
      },
      {
        "id": "punto_ciego",
        "puntos": 8,
        "cuando": [
          { "fecha_actualizacion_crm": "null" },
          { "cualquier_evento": ["sim_swap.swap_date", "porting_history.port_date"] }
        ]
      },
      {
        "id": "validacion_legitima",
        "puntos": -10,
        "cuando": [
          { "fecha_actualizacion_crm": "not_null" },
          {
            "fecha_actualizacion_crm": {
              "despues_de_cualquier": [
                "sim_swap.swap_date",
                "porting_history.port_date"
              ],
              "evento_en_dias": 365,
              "fuera_de_dias_post_swap": 30
            }
          }
        ]
      },
      { "id": "estabilidad", "puntos": 0, "cuando": [] }
    ]
  }
]
```

With weight 30, the telco caps become **32 / 18 / 10 / 10**.

Body the client sends afterward:

```json
{
  "contract_id": 123,
  "phone_number": "3003575697",
  "phone_prefix": "57",
  "fecha_actualizacion_crm": "2026-09-03"
}
```

### Product age only (`fecha`)

```json
[
  {
    "nombre": "Fecha de apertura de producto",
    "peso": 20,
    "campo": "fecha_apertura_producto",
    "requerido": true,
    "tipo": "fecha",
    "reglas": [
      { "hasta_dias": 7, "puntos": 20 },
      { "hasta_dias": 30, "puntos": 12 },
      { "hasta_dias": 90, "puntos": 6 },
      { "hasta_dias": null, "puntos": 0 }
    ]
  }
]
```

With weight 20, the telco caps are **36 / 20 / 12 / 12**.

```json
{
  "contract_id": 123,
  "phone_number": "3104646511",
  "phone_prefix": "57",
  "fecha_apertura_producto": "2026-08-01"
}
```

Without `fecha_apertura_producto` the API returns **412**.

### Extra pillar and date together

```json
[
  {
    "nombre": "Pilar extra",
    "peso": 20,
    "piso": -10,
    "campo": "fecha_actualizacion_crm",
    "requerido": false,
    "tipo": "cruzado_telco",
    "reglas": [
      {
        "id": "portabilidad_posterior",
        "puntos": 10,
        "cuando": [
          { "fecha_actualizacion_crm": "not_null" },
          { "porting_history.port_date": { "despues_de": "fecha_actualizacion_crm" } }
        ]
      },
      { "id": "estabilidad", "puntos": 0, "cuando": [] }
    ]
  },
  {
    "nombre": "Último contacto",
    "peso": 10,
    "campo": "fecha_ultimo_contacto",
    "requerido": true,
    "tipo": "fecha",
    "reglas": [
      { "hasta_dias": 30, "puntos": 10 },
      { "hasta_dias": null, "puntos": 0 }
    ]
  }
]
```

Extras of 20 and 10: the telco caps are **32 / 18 / 10 / 10**.

```json
{
  "contract_id": 123,
  "phone_number": "3104646511",
  "phone_prefix": "57",
  "fecha_actualizacion_crm": "2026-09-03",
  "fecha_ultimo_contacto": "2026-11-20"
}
```

### Back to the four pillars

Ask Become to leave the contract with only the four telco pillars:

- `telco_risk_pilar_extra` set to `null` or `[]`

The request body goes back to the minimum in [Telco score](telco-risk.md#four-pillars-only).

## `cruzado_telco` predicates

| Form in `cuando` | Meaning |
|---|---|
| `{ "<campo>": "not_null" }` or `"null"` | The body date is present or absent |
| `{ "sim_swap.swap_date": "existe" }` | There is a usable SIM swap date |
| `{ "sim_swap.swap_date": { "despues_de": "<campo>" } }` | The SIM swap is after the body date |
| `{ "porting_history.port_date": { "despues_de": "<campo>" } }` | The port is after the body date |
| `{ "<campo>": { "dias_despues_de": "sim_swap.swap_date", "min": 0, "max": 30 } }` | The body date falls 0 to 30 days after the swap |
| `{ "<campo>": { "despues_de_cualquier": ["..."], "evento_en_dias": 365, "fuera_de_dias_post_swap": 30 } }` | Legitimate check: the business date is after some event, inside the given window and outside the short post-swap window |
| `{ "cualquier_evento": ["sim_swap.swap_date", "porting_history.port_date"] }` | At least one event has a usable date |

`cuando` is an AND. The first true rule wins. `cuando: []` is always true and works as a fallback, for example `estabilidad`.

## Request text

```text
Subject: Extra pillar request telcoRisk — contract 123

Contract: 123 (company ACME)
Environment: testing first, then production
Type: cruzado_telco
Breakdown name: Pilar extra
Body field: fecha_actualizacion_crm (YYYY-MM-DD or null)
Required: false
Weight: 30 (floor -10)
Rules: use Become's extra pillar template (doble_evento → estabilidad)

After activation, the backend will send:
POST /api/v1/telcoRisk
{
  "contract_id": 123,
  "phone_number": "<msisdn>",
  "phone_prefix": "57",
  "fecha_actualizacion_crm": "<YYYY-MM-DD or null>"
}
```
