# WhiteFlag Encode

```HTTP
POST /v1/whiteflag/encode/
```

Encodes a WhiteFlag protocol message into its standardized binary format. This endpoint takes structured WhiteFlag message data and converts it into the protocol's hexadecimal representation for transmission or storage.

## Authentication

This endpoint does not require authentication.

## Request Body

```json
{
  "prefix": "string",
  "version": "string", 
  "encryptionIndicator": "string",
  "duressIndicator": "string",
  "messageCode": "string",
  "referenceIndicator": "string",
  "referencedMessage": "string",
  "verificationMethod": "string",
  "verificationData": "string"
}
```

### Parameters

- **prefix** (string, required): Protocol prefix, typically "WF"
- **version** (string, required): Protocol version, typically "1"
- **encryptionIndicator** (string, required): "0" for unencrypted, "1" for encrypted
- **duressIndicator** (string, required): "0" for normal, "1" for duress
- **messageCode** (string, required): Message type code (A, K, T, E, P, S, I, M, R)
- **referenceIndicator** (string, required): Reference type ("0" for none, "1-4" for various reference types)
- **referencedMessage** (string, required): Hash of referenced message (64-character hex, use zeros if none)
- **verificationMethod** (string, optional): Authentication method identifier
- **verificationData** (string, optional): Authentication data

## Response

### Success Response (200 OK)

```json
{
  "encoded": "574631000000000000000000000000000000000000000000000000000000000000000000",
  "messageHash": "a1b2c3d4e5f6789012345678901234567890abcdef1234567890abcdef123456"
}
```

### Error Response (400 Bad Request)

```json
{
  "error": "Invalid message format",
  "details": "Missing required field: messageCode"
}
```

## Example Usage

```bash
# Encode a test message
curl -X POST https://fennel.network/api/v1/whiteflag/encode/ \
  -H "Content-Type: application/json" \
  -d '{
    "prefix": "WF",
    "version": "1",
    "encryptionIndicator": "0",
    "duressIndicator": "0",
    "messageCode": "T",
    "referenceIndicator": "0",
    "referencedMessage": "0000000000000000000000000000000000000000000000000000000000000000",
    "verificationMethod": "1",
    "verificationData": "test_data"
  }'

# Encode an emergency signal
curl -X POST https://fennel.network/api/v1/whiteflag/encode/ \
  -H "Content-Type: application/json" \
  -d '{
    "prefix": "WF",
    "version": "1",
    "encryptionIndicator": "0",
    "duressIndicator": "0",
    "messageCode": "E",
    "referenceIndicator": "0",
    "referencedMessage": "0000000000000000000000000000000000000000000000000000000000000000"
  }'
```

## Message Codes

- **A**: Authentication message
- **K**: Key exchange/cryptographic data
- **T**: Test message
- **E**: Emergency signal
- **P**: Protective signal (safe zones, no-strike areas)
- **S**: Status signal (infrastructure status)
- **I**: Infrastructure signal (facilities, resources)
- **M**: Mission signal (operations, activities)
- **R**: Request signal (assistance requests)

## Notes

- The encoded output is a hexadecimal string representing the binary WhiteFlag message
- The message hash can be used for referencing in subsequent messages
- All WhiteFlag messages must include the standard header fields (prefix through referencedMessage)
- Optional fields depend on the specific message code being used
- This endpoint requires the WhiteFlag CLI service to be operational
- Encoding follows the official WhiteFlag protocol specification
- The encoded message can be transmitted via blockchain, radio, or other communication channels
