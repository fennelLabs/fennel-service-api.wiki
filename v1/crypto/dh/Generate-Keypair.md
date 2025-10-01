# Generate Keypair

```HTTP
POST /v1/crypto/dh/generate_keypair/
```

Generates a new Diffie-Hellman keypair for the authenticated user. This creates both public and private keys that can be used for establishing secure communication channels.

## Authentication

This endpoint requires authentication. Include your token in the Authorization header:

```
Authorization: Token your_auth_token_here
```

## Request Body

This endpoint does not require a request body.

## Response

### Success Response (200 OK)

```json
{
  "success": true,
  "public_key": "04a1b2c3d4e5f6...",
  "secret_key": "1a2b3c4d5e6f..."
}
```

### Error Response (500 Server Error)

```html
<!doctype html>
<html lang="en">
<head>
  <title>Server Error (500)</title>
</head>
<body>
  <h1>Server Error (500)</h1><p></p>
</body>
</html>
```

**Note**: This endpoint may return a 500 error if the Fennel CLI service is not available.

## Example Usage

```bash
curl -X POST https://fennel.network/api/v1/crypto/dh/generate_keypair/ \
  -H "Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b" \
  -H "Content-Type: application/json"
```

## Notes

- This endpoint creates or updates the user's Diffie-Hellman keypair in the database
- The public key can be shared with other users to establish encrypted communication
- The private key is securely stored and should never be shared
- Each user can only have one active keypair at a time
- Calling this endpoint multiple times will replace the existing keypair