# Reset Password

```HTTP
POST /v1/auth/reset_password/
```

Initiates a password reset process by sending a reset token to the user's email address.

## Request Body

```json
{
  "email": "string"
}
```

### Parameters

- **email** (string, required): Email address associated with the account

## Response

### Success Response (200 OK)

```json
{
  "status": "OK"
}
```

### Error Response (400 Bad Request)

```json
{
  "email": ["This field is required."]
}
```

## Example Usage

```bash
curl -X POST https://fennel.network/api/v1/auth/reset_password/ \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@example.com"
  }'
```

## Notes

- This endpoint will send a password reset email to the provided email address if an account exists with that email
- The email will contain a secure reset token and a link to reset the password
- The reset token has a limited validity period (typically 24 hours)
- For security reasons, the response is the same whether the email exists or not
- The reset email will be sent from `info@fennellabs.com` with the subject "Password Reset for Fennel Network"
- After receiving the email, use the token with `/v1/auth/reset_password/verify_token/` to verify it's valid
- Then use the token with the password reset confirmation endpoint to set a new password
- If no account exists with the provided email, no email will be sent, but the response will still indicate success
