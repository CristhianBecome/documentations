# JWT authentication

Endpoint that issues the JWT access token required to call an API resource. Send the `grant_type` of the endpoint you are about to call. The exact value is documented on that resource's page.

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
| `grant_type` | string | Yes | Token scope for the resource you will call. For this API: `standalone:migration_co` |

```json
{
  "client_id": "your_client_id",
  "client_secret": "your_client_secret",
  "grant_type": "standalone:migration_co"
}
```

### Example request

```bash
curl --location 'https://api.svi.becomedigital.net/api/v1/auth' \
--header 'Content-Type: application/json' \
--data '{
    "client_id": "demo_client_123",
    "client_secret": "demo_secret_456_ABCDEFGH",
    "grant_type": "standalone:migration_co"
}'
```

### API responses

#### ✅ **200 - Authentication succeeded**
```json
{
  "access_token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9...",
  "exp": 1703123456,
  "iat": 1703119856
}
```

#### ⚠️ **200 - Inactive credentials**
```json
{
  "msg": "credential inactive"
}
```

### Error handling

#### **400 - Bad Request**

**The request is not JSON:**
```json
{ "msg": "Missing JSON in request" }
```

**Missing client_id:**
```json
{ "msg": "Missing client_id parameter" }
```

**Missing client_secret:**
```json
{ "msg": "Missing client_secret parameter" }
```

**Invalid grant_type:**
```json
{ "msg": "Invalid grant_type" }
```

#### **401 - Unauthorized**

**Invalid credentials:**
```json
{ "msg": "Invalid login details" }
```

#### **404 - Not Found**

**Company not found:**
```json
{ "error": "Not Found" }
```

### Validation process

The API validates the request in this order:

1. **JSON format** → 400 if the request is not valid JSON
2. **Parameters** → 400 if `client_id`, `client_secret`, or `grant_type` is missing
3. **grant_type** → 400 if the `grant_type` is not recognized
4. **Client** → 401 if the client_id does not exist
5. **Active status** → 200 if the credentials are inactive
6. **Company** → 404 if the company does not exist
7. **Password** → 401 if the client_secret is wrong
8. **Success** → 200 with a JWT scoped to the requested `grant_type`

### Important

- The JWT carries the client, the company, and the authorized scope (`grant_type`)
- `exp` and `iat` are Unix timestamps for expiration and issuance
- The `grant_type` for this API is `standalone:migration_co`
- Request a separate token for each resource. A token issued for one `grant_type` does not work for another
- Keep the `access_token` and send it on requests to the endpoint for that `grant_type`
- If the requested `grant_type` fails or the token does not authorize the operation, ask support to enable it for that user
