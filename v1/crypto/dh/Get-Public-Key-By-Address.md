# Get Public Key By Address

```HTTP
POST /v1/crypto/dh/get_public_key_by_address/
```

Retrieves the public Diffie-Hellman key for a user by their blockchain address. This key can be used to establish encrypted communication with that user.

## Authentication

This endpoint requires authentication. Include your token in the Authorization header:

```
Authorization: Token your_auth_token_here
```

## Request Body

```json
{
  "address": "string"
}
```

### Parameters

- **address** (string, required): Blockchain address of the user whose public key you want to retrieve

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
curl -X POST https://fennel.network/api/v1/crypto/dh/get_public_key_by_address/ \
  -H "Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b" \
  -H "Content-Type: application/json" \
  -d '{
    "address": "5GrwvaEF5zXb26Fz9rcQpDWS57CtERHpNehXCPcNoHGKutQY"
  }'
```

## Notes

- The user must have generated a keypair using `/v1/crypto/dh/generate_keypair/` first
- The address must be associated with a user account that has generated keys
- Public keys are safe to share and are needed for establishing encrypted communication
- Use this public key with your private key to generate a shared secret
- The address must be a valid blockchain address format