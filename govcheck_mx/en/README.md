# Mexico CURP API — GovChecks

**Standalone API documentation for Mexican CURP validation.** It lets you integrate identity lookup against official RENAPO records (Registro Nacional de Población) in applications that authenticate with JWT.

When you send the CURP and the contract, the API returns the lookup result from official Mexican records. There are two response versions (`v1` and `v2`) with different HTTP contracts.

## Main features

- Lookup against official RENAPO records
- Two response versions (`v1` and `v2`)
- Real-time responses
- Authentication with JWT tokens
- CURP format validation
- Straightforward integration

## Base URLs

- **Production:** `https://api.svi.becomedigital.net/api/v1`

## Getting started

1. [Get access credentials](authentication.md)
2. [Run a CURP validation](endpoints/curp.md)

## Contract requirements

The contract must have CURP validation enabled (`can_mexican_curp`).
