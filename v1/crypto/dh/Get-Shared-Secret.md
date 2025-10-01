# Get Shared Secret

```HTTP
POST /v1/crypto/dh/get_shared_secret/
```

Generates a shared secret using Diffie-Hellman key exchange. This shared secret can be used for symmetric encryption between two parties.

## Authentication

This endpoint requires authentication. Include your token in the Authorization header:

```
Authorization: Token your_auth_token_here
```

## Request Body

```json
{
  "secret": "string",
  "public": "string"
}
```

### Parameters

- **secret** (string, required): Your private key
- **public** (string, required): The other party's public key

## Response

### Success Response (200 OK)

```json
{
  "success": "shared secret created",
  "shared_secret": "a1b2c3d4e5f6g7h8..."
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

**Note**: This endpoint may return a 500 error if the Fennel CLI service is not available or if required parameters are missing.

## Example Usage

```bash
curl -X POST https://fennel.network/api/v1/crypto/dh/get_shared_secret/ \
  -H "Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b" \
  -H "Content-Type: application/json" \
  -d '{
    "secret": "your_private_key_here",
    "public": "other_party_public_key_here"
  }'
```

## Notes

- The shared secret is generated using the Fennel CLI service
- Both parties will generate the same shared secret when using each other's public keys
- The shared secret should be used immediately and not stored long-term
- This endpoint requires the Fennel CLI service to be operational
- The shared secret can be used with encrypt/decrypt message endpoints