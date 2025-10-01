# Is This Encrypted

```HTTP
POST /v1/crypto/dh/whiteflag/is_this_encrypted/
```

Checks whether a WhiteFlag message is encrypted by examining the 7th character of the message. This is useful for determining if a message needs decryption before processing.

## Authentication

This endpoint requires authentication. Include your token in the Authorization header:

```
Authorization: Token your_auth_token_here
```

## Request Body

```json
{
  "message": "string"
}
```

### Parameters

- **message** (string, required): The WhiteFlag message to check

## Response

### Success Response (200 OK)

For encrypted message:
```json
{
  "encrypted": true
}
```

For unencrypted message:
```json
{
  "encrypted": false
}
```

### Error Response (400 Bad Request)

```json
{
  "message": ["This field is required."]
}
```

## Example Usage

```bash
curl -X POST https://fennel.network/api/v1/crypto/dh/whiteflag/is_this_encrypted/ \
  -H "Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b" \
  -H "Content-Type: application/json" \
  -d '{
    "message": "WF1A10E183D4F2B8C7E9A1B2C3D4E5F6G7H8I9J0K1L2M3N4O5P6Q7R8S9T0U1V2W3X4Y5Z6"
  }'
```

## Notes

- The encryption status is determined by checking if the 7th character of the message is '1'
- Character position 7 = '1' indicates encrypted message
- Character position 7 = '0' indicates unencrypted message  
- This follows the WhiteFlag protocol specification for encryption flags
- Use this endpoint before attempting to decode/decrypt messages
