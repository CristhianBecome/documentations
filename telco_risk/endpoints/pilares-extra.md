# Pilares adicionales

El integrador no escribe la configuración del contrato. La solicita a Become (customer success, implementación o soporte). Become carga el JSON en `telco_risk_pilar_extra`.

Hasta que Become confirme la carga, no envíe ese campo en [`POST /telcoRisk`](telco-risk.md): si el contrato lo exige y falta, la API responde **412**.

## Qué debe incluir la solicitud

1. `contract_id` y compañía.
2. Tipo de pilar: `cruzado_telco` (una fecha de negocio contra eventos telco) y/o `fecha` (antigüedad de un campo respecto a hoy).
3. Nombre visible en el desglose (`nombre`).
4. Peso del pilar, de 1 a 96. La suma de extras no puede dejar un pilar telco en 0.
5. Nombre del campo que irá en el body (`campo`, snake_case).
6. Si el campo es obligatorio en cada request (`requerido`).
7. Reglas de puntuación, en tabla o en JSON.
8. Fecha deseada de activación y ambiente. Active primero en pruebas.

## Cómo queda guardado

`telco_risk_pilar_extra` es un array. No es el body de la API pública. El orden de evaluación es: primero todos los `cruzado_telco`, después los `fecha`. Al sumar pesos, los cuatro pilares telco se redistribuyen para que los techos sigan sumando 100.

### Solo CRM (`cruzado_telco`)

```json
[
  {
    "nombre": "Contexto Apollo CRM",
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

Con peso 30, los techos telco pasan a **32 / 18 / 10 / 10**.

Body que el cliente usa después:

```json
{
  "contract_id": 123,
  "phone_number": "3003575697",
  "phone_prefix": "57",
  "fecha_actualizacion_crm": "2026-09-03"
}
```

### Solo antigüedad de producto (`fecha`)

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

Con peso 20, los techos telco quedan en **36 / 20 / 12 / 12**.

```json
{
  "contract_id": 123,
  "phone_number": "3104646511",
  "phone_prefix": "57",
  "fecha_apertura_producto": "2026-08-01"
}
```

Sin `fecha_apertura_producto` la API responde **412**.

### CRM y fecha juntos

```json
[
  {
    "nombre": "Contexto Apollo CRM",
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

Extras de 20 y 10: los techos telco quedan en **32 / 18 / 10 / 10**.

```json
{
  "contract_id": 123,
  "phone_number": "3104646511",
  "phone_prefix": "57",
  "fecha_actualizacion_crm": "2026-09-03",
  "fecha_ultimo_contacto": "2026-11-20"
}
```

### Volver a los cuatro pilares

Solicite a Become dejar el contrato solo con los cuatro pilares telco:

- `telco_risk_pilar_extra` en `null` o `[]`

El body de uso vuelve al mínimo de [Score telco](telco-risk.md#solo-cuatro-pilares).

## Predicados de `cruzado_telco`

| Forma en `cuando` | Significado |
|---|---|
| `{ "<campo>": "not_null" }` o `"null"` | La fecha del body está presente o ausente |
| `{ "sim_swap.swap_date": "existe" }` | Hay fecha de SIM swap utilizable |
| `{ "sim_swap.swap_date": { "despues_de": "<campo>" } }` | El SIM swap es posterior a la fecha del body |
| `{ "porting_history.port_date": { "despues_de": "<campo>" } }` | El porteo es posterior a la fecha del body |
| `{ "<campo>": { "dias_despues_de": "sim_swap.swap_date", "min": 0, "max": 30 } }` | La fecha del body cae de 0 a 30 días después del swap |
| `{ "<campo>": { "despues_de_cualquier": ["..."], "evento_en_dias": 365, "fuera_de_dias_post_swap": 30 } }` | Validación legítima: la fecha de negocio es posterior a algún evento, dentro de la ventana indicada y fuera de la ventana corta post-swap |
| `{ "cualquier_evento": ["sim_swap.swap_date", "porting_history.port_date"] }` | Hay al menos un evento con fecha usable |

`cuando` es un AND. Gana la primera regla verdadera. `cuando: []` es siempre verdadero y sirve de cierre, por ejemplo `estabilidad`.

## Texto de solicitud

```text
Asunto: Solicitud pilar extra telcoRisk — contrato 123

Contrato: 123 (compañía ACME)
Ambiente: pruebas primero, luego producción
Tipo: cruzado_telco
Nombre en desglose: Contexto Apollo CRM
Campo en el body: fecha_actualizacion_crm (YYYY-MM-DD o null)
Requerido: false
Peso: 30 (piso -10)
Reglas: usar plantilla Become Apollo (doble_evento → estabilidad)

Tras activar, el backend enviará:
POST /api/v1/telcoRisk
{
  "contract_id": 123,
  "phone_number": "<msisdn>",
  "phone_prefix": "57",
  "fecha_actualizacion_crm": "<YYYY-MM-DD o null>"
}
```
