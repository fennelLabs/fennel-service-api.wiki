# WhiteFlag Decode

```HTTP
POST /v1/whiteflag/decode/
```

Decodes a WhiteFlag protocol message from its binary hexadecimal format back into structured data. This endpoint takes encoded WhiteFlag messages and converts them into human-readable JSON format.

## Authentication

This endpoint does not require authentication.

## Request Body

```json
{
  "message": "string",
  "sender_group": "string"
}
```

### Parameters

- **message** (string, required): Hexadecimal encoded WhiteFlag message
- **sender_group** (string, optional): API group name of the message sender for decryption

## Response

### Success Response (200 OK)

```json
{
  "prefix": "WF",
  "version": "1",
  "encryptionIndicator": "0",
  "duressIndicator": "0",
  "messageCode": "T",
  "referenceIndicator": "0",
  "referencedMessage": "0000000000000000000000000000000000000000000000000000000000000000",
  "verificationMethod": "1",
  "verificationData": "test_data",
  "messageHash": "a1b2c3d4e5f6789012345678901234567890abcdef1234567890abcdef123456"
}
```

### Error Response (400 Bad Request)

```json
{
  "error": "Invalid message format",
  "details": "Unable to decode hexadecimal message"
}
```

## Example Usage

```bash
# Decode a WhiteFlag message
curl -X POST https://fennel.network/api/v1/whiteflag/decode/ \
  -H "Content-Type: application/json" \
  -d '{
    "message": "574631000000000000000000000000000000000000000000000000000000000000000000"
  }'

# Decode with sender group for encrypted messages
curl -X POST https://fennel.network/api/v1/whiteflag/decode/ \
  -H "Content-Type: application/json" \
  -d '{
    "message": "574631100000000000000000000000000000000000000000000000000000000000000000",
    "sender_group": "humanitarian_org"
  }'
```

## Decoded Message Structure

The decoded response includes all WhiteFlag protocol fields:

### Standard Header Fields
- **prefix**: Protocol identifier ("WF")
- **version**: Protocol version
- **encryptionIndicator**: "0" for plaintext, "1" for encrypted
- **duressIndicator**: "0" for normal conditions, "1" for duress
- **messageCode**: Type of message (A, K, T, E, P, S, I, M, R)
- **referenceIndicator**: How this message references others
- **referencedMessage**: Hash of referenced message

### Message-Specific Fields
Additional fields depend on the message code:
- **Authentication (A)**: verificationMethod, verificationData
- **Key Exchange (K)**: cryptoDataType, cryptoData
- **Emergency (E)**: subjectCode, datetime, duration, objectType, objectLatitude, objectLongitude
- **Test (T)**: pseudoMessageCode plus fields for that message type

## Notes

- This endpoint can decode both encrypted and unencrypted WhiteFlag messages
- For encrypted messages, provide the sender_group to attempt decryption
- The messageHash field is calculated during decoding and can be used for referencing
- Invalid or corrupted messages will return detailed error information
- This endpoint requires the WhiteFlag CLI service to be operational
- Decoding follows the official WhiteFlag protocol specification
- Some message types have additional fields beyond the standard header
- Encrypted messages require proper cryptographic key exchange between parties
