# Reset Password Confirm

```HTTP
POST /v1/auth/reset_password/verify_token/
```

Verifies that a password reset token is valid before allowing the user to reset their password.

## Request Body

```json
{
  "token": "string"
}
```

### Parameters

- **token** (string, required): Password reset token received via email

## Response

### Success Response (200 OK)

```json
{
  "status": "OK"
}
```

### Error Response (404 Not Found)

```json
{
  "status": "invalid"
}
```

```json
{
  "status": "expired"
}
```

```json
{
  "status": "irrelevant"
}
```

## Example Usage

```bash
curl -X POST https://fennel.network/api/v1/auth/reset_password/verify_token/ \
  -H "Content-Type: application/json" \
  -d '{
    "token": "abc123def456ghi789"
  }'
```

## Response Status Codes

- **"OK"**: Token is valid and can be used to reset the password
- **"invalid"**: Token does not exist or is malformed
- **"expired"**: Token has expired (typically after 24 hours)
- **"irrelevant"**: User account does not have a usable password (account may be inactive)

## Notes

- This endpoint should be called before attempting to reset the password to verify the token is still valid
- Tokens have a limited validity period (typically 24 hours from creation)
- Expired tokens are automatically deleted from the system
- If the token is valid ("OK" status), you can proceed with the password reset confirmation
- The token is obtained from the password reset email sent by `/v1/auth/reset_password/`
- This verification step helps prevent unauthorized password resets and provides better user experience
- After successful verification, use the token with the password reset confirmation endpoint to set the new password
