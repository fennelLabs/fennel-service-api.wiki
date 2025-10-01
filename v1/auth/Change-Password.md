# Change Password

```HTTP
POST /v1/auth/change_password/
```

Changes the password for the currently authenticated user. Requires the current password for verification.

## Authentication

This endpoint requires authentication. Include your token in the Authorization header:

```
Authorization: Token your_auth_token_here
```

## Request Body

```json
{
  "old_password": "string",
  "new_password": "string"
}
```

### Parameters

- **old_password** (string, required): Current password for verification
- **new_password** (string, required): New password to set

## Response

### Success Response (200 OK)

```json
"Password updated successfully."
```

### Error Response (400 Bad Request)

```json
{
  "old_password": ["Wrong password."]
}
```

```json
{
  "new_password": ["This password is too short. It must contain at least 8 characters."]
}
```

```json
{
  "new_password": ["This password is too common."]
}
```

## Example Usage

```bash
curl -X POST https://fennel.network/api/v1/auth/change_password/ \
  -H "Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b" \
  -H "Content-Type: application/json" \
  -d '{
    "old_password": "currentpassword123",
    "new_password": "newsecurepassword456"
  }'
```

## Notes

- The `old_password` must match the user's current password for the change to be successful
- The `new_password` must meet Django's password validation requirements:
  - Minimum 8 characters
  - Cannot be too common
  - Cannot be too similar to user information
  - Must contain a mix of letters, numbers, and special characters
- After successfully changing the password, the user will need to log in again with the new password
- The current authentication token remains valid after password change
- If the old password is incorrect, a 400 Bad Request error will be returned
