# Get User

```HTTP
GET /v1/auth/user/
```

Retrieves information about the currently authenticated user, including their blockchain account details if available.

> **Note**: This endpoint has been part of the API since the initial commit but was missing from the original GitHub wiki documentation. It has been added to fill this documentation gap.

## Authentication

This endpoint requires authentication. Include your token in the Authorization header:

```
Authorization: Token your_auth_token_here
```

## Response

### Success Response (200 OK)

```json
{
  "id": 18,
  "username": "testuser123",
  "email": "test@example.com",
  "keys": null
}
```

### Error Response (401 Unauthorized)

```json
{
  "detail": "Authentication credentials were not provided."
}
```

## Example Usage

```bash
curl -X GET https://fennel.network/api/v1/auth/user/ \
  -H "Authorization: Token 88169f520322f73c557ce5c0762e60553a826d2d5d70688b3ee8df535c03b309"
```

## Notes

- Returns information about the user associated with the provided authentication token
- The `keys` object will be `null` initially for new users - you need to create a blockchain account using `/v1/fennel/create_account/`
- If `keys` is `null`, call `/v1/fennel/create_account/` to set up your blockchain account
- This endpoint is useful for verifying your authentication status and checking your account setup
