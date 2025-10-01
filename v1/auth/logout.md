# Logout

```HTTP
POST /v1/auth/logout/
```

Invalidates the current authentication token, effectively logging out the user from the API.

## Authentication

This endpoint requires authentication. Include your token in the Authorization header:

```
Authorization: Token your_auth_token_here
```

## Request Body

This endpoint does not require a request body.

## Response

### Success Response (204 No Content)

The logout request is successful and the token has been invalidated. No response body is returned.

### Error Response (401 Unauthorized)

```json
{
  "detail": "Authentication credentials were not provided."
}
```

## Example Usage

```bash
curl -X POST https://fennel.network/api/v1/auth/logout/ \
  -H "Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b"
```

## Notes

- After calling this endpoint, the provided authentication token will be invalidated and can no longer be used for API requests
- You will need to call `/v1/auth/login/` again to obtain a new token for future API access
- This endpoint uses Knox token authentication, which provides secure token management
- The response will be empty (204 No Content) on successful logout
- If you attempt to use the invalidated token for subsequent requests, you will receive a 401 Unauthorized error
