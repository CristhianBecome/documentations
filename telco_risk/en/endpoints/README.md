# Endpoints

The Score telco API exposes the following endpoints:

## Authentication
- **POST** `/auth` - Obtain a JWT access token (`grant_type`: `standalone:telco`)

## Risk evaluation
- **POST** [`/telcoRisk`](telco-risk.md) - Evaluate the risk of a mobile number (`grant_type`: `standalone:telco`, scope `full_access`)

## Configuration
- [Extra pillars](pilares-extra.md) - Ask Become to configure an extra pillar on the contract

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
