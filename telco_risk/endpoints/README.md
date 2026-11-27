# Endpoints

La API Score telco proporciona los siguientes endpoints principales:

## Autenticación
- **POST** `/auth` - Obtener token de acceso JWT (`grant_type`: `standalone:telco`)

## Evaluación de riesgo
- **POST** [`/telcoRisk`](telco-risk.md) - Evaluar el riesgo de un número móvil (`grant_type`: `standalone:telco`)

## Configuración
- [Pilares adicionales](pilares-extra.md) - Solicitar a Become un pilar `cruzado_telco` o `fecha` en el contrato

## URLs base por ambiente

| Ambiente | URL Base |
|----------|----------|
| Producción | `https://api.svi.becomedigital.net/api/v1` |

## Headers requeridos

Todas las solicitudes (excepto `/auth`) deben incluir:

```http
Content-Type: application/json
Authorization: Bearer <tu_jwt_token>
```
