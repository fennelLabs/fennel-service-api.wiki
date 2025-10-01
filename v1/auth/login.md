# Login

```HTTP
POST /v1/auth/login/
```

Authenticates a user with their username and password, returning an authentication token for API access. This endpoint provides the authentication token needed for all subsequent API calls.

## Request Body

```json
{
  "username": "string",
  "password": "string"
}
```

### Parameters

- **username** (string, required): Username of the account
- **password** (string, required): Password for the account

## Response

### Success Response (200 OK)

```json
{
  "user": {
    "id": 18,
    "username": "testuser123",
    "email": "test@example.com",
    "keys": null
  },
  "token": "88169f520322f73c557ce5c0762e60553a826d2d5d70688b3ee8df535c03b309"
}
```

### Error Response (400 Bad Request)

```json
{
  "non_field_errors": ["Unable to authenticate with provided credentials"]
}
```

## Example Usage

```bash
curl -X POST https://fennel.network/api/v1/auth/login/ \
  -H "Content-Type: application/json" \
  -d '{
    "username": "testuser123",
    "password": "testpass123"
  }'
```

## Notes

- **Essential for API-First Development**: This endpoint is the first step for partners developing against the live Fennel APIs
- **Token Management**: Upon successful login, you will receive an authentication token that should be included in the `Authorization` header for all subsequent API requests
- **Token Format**: Use the format: `Authorization: Token 88169f520322f73c557ce5c0762e60553a826d2d5d70688b3ee8df535c03b309`
- **Blockchain Account**: The `keys` object will be `null` initially - partners need to create a blockchain account separately using `/v1/fennel/create_account/`
- **Live API Testing**: This endpoint connects to the live production APIs at `https://fennel.network/api/v1/`
- **Error Handling**: Invalid credentials will return a 400 Bad Request with an authentication error message
- **Real Blockchain Integration**: All subsequent API calls will interact with the live Fennel blockchain network
