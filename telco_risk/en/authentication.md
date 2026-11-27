# Authentication

To access the Score telco API, authenticate with a JWT access token. The authentication endpoint validates the client credentials and the requested `grant_type`, and returns a token scoped to that resource. Include that token in requests to the corresponding endpoint.

## Authentication process

1. **Get credentials:** Request your `client_id` and `client_secret` from Become Digital support
2. **Identify the resource:** Check the documentation of the endpoint you will call to find the required `grant_type`
3. **Issue a token:** Call `/auth` with your credentials and the `grant_type` for that resource
4. **Use the token:** Send the JWT in the `Authorization: Bearer <token>` header on requests to that resource

> The `grant_type` for each endpoint is documented on that resource's page. For the endpoints in this API, the required value is `standalone:telco`. The token for `POST /telcoRisk` must also include the scope `full_access`.

## Authentication flow

```
Client → [Look up the endpoint grant_type] → [POST /auth with credentials + grant_type] → API
API → [Validates credentials and grant_type] → Returns a JWT
Client → [Sends the JWT in headers] → Calls the protected endpoint
```

## Security considerations

- ⚠️ **Never expose** the `client_secret` in client-side code
- 🔒 **Store access tokens securely**
- ⏰ **Tokens expire** after **1 hour** by default
- 🔄 **Refresh tokens automatically** when they expire
- 🔑 **Password resets** must be requested from technical support

## Token expiration

The JWT expires after **1 hour** by default. Support can change that limit on request.

> **Important:** Once the **token** has **expired**, call `/auth` again with the same credentials and the **same `grant_type`** of the resource you are going to call.

## Available environments

Become Digital provides access credentials (`client_id` and `client_secret`) for:

- **Testing**
- **Production**

Use the credentials that match the environment you are working in.

## Using the token

Send the token in the `Authorization` header on later requests:

```http
Authorization: Bearer <your_jwt_token>
```

Every request to a protected endpoint (except `/auth`) must include this header. The token must have been issued with the `grant_type` documented for that resource.

## Next steps

- [Authentication endpoint →](endpoints/auth.md)
- [Evaluate telco risk →](endpoints/telco-risk.md)
