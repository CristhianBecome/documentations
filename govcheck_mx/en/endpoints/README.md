# Endpoints

The Mexico CURP API (GovChecks) exposes the following endpoints:

## Authentication
- **POST** `/auth` - Obtain a JWT access token (`grant_type`: `standalone:govchecks`)

## CURP validation
- **POST** `/govchecks/mx/curp` - Mexico CURP validation (v1) (`grant_type`: `standalone:govchecks`)
- **POST** `/govchecks/mx/curp/v2` - Mexico CURP validation (v2) (`grant_type`: `standalone:govchecks`)

## Base URLs by environment

| Environment | Base URL |
|-------------|----------|
| Production | `https://api.svi.becomedigital.net/api/v1` |

## Required headers

Every request except `/auth` must include:

```http
Content-Type: application/json
Authorization: Bearer <your_jwt_token>
```

## Requirements

- **Grant type:** `standalone:govchecks`
- **Contract:** CURP validation must be enabled (`can_mexican_curp`)
