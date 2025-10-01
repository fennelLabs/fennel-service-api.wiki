# Get Public Key By Username

```HTTP
POST /v1/crypto/dh/get_public_key_by_username/
```

Retrieves the public Diffie-Hellman key for a user by their username. This key can be used to establish encrypted communication with that user.

## Authentication

This endpoint requires authentication. Include your token in the Authorization header:

```
Authorization: Token your_auth_token_here
```

## Request Body

```json
{
  "username": "string"
}
```

### Parameters

- **username** (string, required): Username of the user whose public key you want to retrieve

## Response

### Success Response (200 OK)

```json
{
  "public_key": "04a1b2c3d4e5f6..."
}
```

### Error Response (200 OK - No Key Found)

```json
{
  "public_key": null
}
```

## Example Usage

```bash
curl -X POST https://fennel.network/api/v1/crypto/dh/get_public_key_by_username/ \
  -H "Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b" \
  -H "Content-Type: application/json" \
  -d '{
    "username": "targetuser123"
  }'
```

## Notes

- The user must have generated a keypair using `/v1/crypto/dh/generate_keypair/` first
- Public keys are safe to share and are needed for establishing encrypted communication
- Use this public key with your private key to generate a shared secret
- The username must match exactly (case-sensitive)