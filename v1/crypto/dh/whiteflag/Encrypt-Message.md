# Encrypt WhiteFlag Message

```HTTP
POST /v1/crypto/dh/whiteflag/encrypt_message/
```

Encrypts a WhiteFlag protocol message using a shared secret derived from Diffie-Hellman key exchange. This endpoint is specifically designed for WhiteFlag protocol compliance and allows for secure, private WhiteFlag communication between parties on the blockchain.

## Authentication

This endpoint requires authentication. Include your token in the Authorization header:

```
Authorization: Token your_auth_token_here
```

## Request Body

```json
{
  "message": "string",
  "shared_secret": "string"
}
```

### Parameters

- **message** (string, required): The WhiteFlag message to encrypt
- **shared_secret** (string, required): Shared secret generated from Diffie-Hellman key exchange

## Response

### Success Response (200 OK)

```json
{
  "encrypted": "WF1A00E183D4F2B8C7E9..."
}
```

### Error Response (400 Bad Request)

```json
{
  "error": {
    "message": ["This field is required."],
    "shared_secret": ["This field is required."]
  }
}
```

## Example Usage

```bash
curl -X POST https://fennel.network/api/v1/crypto/dh/whiteflag/encrypt_message/ \
  -H "Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b" \
  -H "Content-Type: application/json" \
  -d '{
    "message": "WF1A00E183D4F2B8C7E9A1B2C3D4E5F6G7H8I9J0K1L2M3N4O5P6Q7R8S9T0U1V2W3X4Y5Z6",
    "shared_secret": "a1b2c3d4e5f6g7h8..."
  }'
```

## Notes

- The message must be a valid WhiteFlag message format
- The shared secret should be generated using `/v1/crypto/dh/get_shared_secret/`
- The encrypted message can be transmitted over unsecured channels
- Only users with the corresponding shared secret can decrypt the message
- This endpoint uses the Fennel CLI service for encryption operations
- The encrypted message maintains WhiteFlag protocol structure