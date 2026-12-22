# JWT Authentication

Endpoint to obtain the JWT access token required to consume an API resource. You must provide the `grant_type` for the endpoint you will call; the exact value is documented on each resource’s page.

## POST `/auth`

### Required headers

```http
Content-Type: application/json
```

### Request parameters

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `client_id` | string | Yes | Client identifier provided by Become Digital |
| `client_secret` | string | Yes | Client secret provided by Become Digital |
| `grant_type` | string | Yes | Token scope based on the resource to consume. See the target endpoint documentation |

```json
{
  "client_id": "your_client_id",
  "client_secret": "your_client_secret",
  "grant_type": "<resource_grant_type>"
}
```

### Request example

```bash
curl --location 'https://api.svi.becomedigital.net/api/v1/auth' \
--header 'Content-Type: application/json' \
--data '{
    "client_id": "demo_client_123",
    "client_secret": "demo_secret_456_ABCDEFGH",
    "grant_type": "<resource_grant_type>"
}'
```

### API responses

#### ✅ **200 - Successful authentication**
```json
{
  "access_token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9...",
  "exp": 1703123456,
  "iat": 1703119856
}
```

### Error handling

#### **400 - Bad Request**

**Missing client_id:**
```json
{ "msg": "Missing client_id parameter" }
```

**Missing client_secret:**
```json
{ "msg": "Missing client_secret parameter" }
```

**Empty grant_type:**
```json
{ "msg": "grant_type must be a non-empty string" }
```

**Invalid grant_type format:**
```json
{ "msg": "Invalid grant_type format: '<grant_type>'" }
```

**Unrecognized grant_type:**
```json
{ "msg": "Unknown grant_type: '<grant_type>'" }
```

#### **401 - Unauthorized**

**Invalid credentials:**
```json
{ "msg": "Invalid login details" }
```

#### **403 - Forbidden**

**Inactive credentials:**
```json
{ "msg": "credential inactive" }
```

**grant_type not allowed for this client:**
```json
{ "msg": "grant_type not allowed for this client" }
```

#### **404 - Not Found**

**Company not found:**
```json
{ "msg": "Company not found" }
```

#### **429 - Too Many Requests**

**Account blocked after failed attempts:**
```json
{
  "error": "Cuenta temporalmente bloqueada",
  "message": "Demasiados intentos fallidos. Intenta nuevamente más tarde"
}
```

### Validation process

The API follows this validation flow:

1. **Parameter validation** → Error 400 if `client_id` or `client_secret` is missing
2. **grant_type validation** → Error 400 if `grant_type` is empty, has an invalid format, or is not recognized. In the KYC integration, `grant_type` is required
3. **Client validation** → Error 401 if the client_id does not exist
4. **Active status validation** → Error 403 if credentials are inactive
5. **Permission validation** → Error 403 if the `grant_type` is not enabled for the client
6. **Company validation** → Error 404 if the company does not exist
7. **Password validation** → Error 401 if the client_secret is incorrect
8. **Successful authentication** → 200 response with a JWT token scoped to the requested `grant_type`

### Important information

- The JWT token contains client, company, and authorized scope (`grant_type`) information
- The `exp` and `iat` fields are Unix timestamps for expiration and issuance dates
- The valid `grant_type` for each resource is indicated in that endpoint’s documentation
- Request a separate token for each resource; a token issued for one `grant_type` does not work for another
- Save the `access_token` to include it in requests to the endpoint associated with that `grant_type`
- If the requested `grant_type` does not work or the token does not authorize the operation, notify the support team to enable the operation for the requested user
