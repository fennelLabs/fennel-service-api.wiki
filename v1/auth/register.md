# Register

```HTTP
POST /v1/auth/register/
```

Creates a new user account in the Fennel Network system and returns an authentication token for immediate use.

## Request Body

```json
{
  "username": "string",
  "email": "string", 
  "password": "string"
}
```

### Parameters

- **username** (string, required): Unique username for the account
- **email** (string, required): Valid email address for the account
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
  "token": "adbaa6b22f0db96e4a53db15ab7227812831641509aada4e1ca4e159f0c74a58"
}
```

### Error Response (400 Bad Request)

```json
{
  "username": ["A user with that username already exists."]
}
```

```json
{
  "email": ["A user with that email already exists."]
}
```

## Example Usage

```bash
curl -X POST https://fennel.network/api/v1/auth/register/ \
  -H "Content-Type: application/json" \
  -d '{
    "username": "testuser123",
    "email": "test@example.com",
    "password": "testpass123"
  }'
```

## Notes

- Upon successful registration, you will receive an authentication token that can be used immediately for API requests
- Include the token in the `Authorization` header for subsequent requests: `Authorization: Token adbaa6b22f0db96e4a53db15ab7227812831641509aada4e1ca4e159f0c74a58`
- The `keys` field in the user object will be `null` initially - you need to create a blockchain account separately using `/v1/fennel/create_account/`
- Usernames and emails must be unique across the system
