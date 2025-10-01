# WhiteFlag Authenticate

```HTTP
POST /v1/whiteflag/authenticate/
```

Creates a WhiteFlag authentication message to establish the identity and credentials of a message sender. Authentication messages are the foundation of trust in the WhiteFlag protocol, allowing recipients to verify message authenticity.

## Authentication

This endpoint does not require API authentication.

## Request Body

```json
{
  "verificationMethod": "string",
  "verificationData": "string"
}
```

### Parameters

- **verificationMethod** (string, required): Authentication method identifier
  - "1": URL verification
  - "2": DNS verification  
  - "3": X.509 certificate
  - "4": Shared secret
- **verificationData** (string, required): Data corresponding to the verification method

## Response

### Success Response (200 OK)

```json
{
  "encoded": "574631000041000000000000000000000000000000000000000000000000000000000000",
  "messageHash": "a1b2c3d4e5f6789012345678901234567890abcdef1234567890abcdef123456"
}
```

### Error Response (400 Bad Request)

```json
{
  "error": "Invalid authentication data",
  "details": "Verification method must be 1, 2, 3, or 4"
}
```

## Example Usage

```bash
# URL verification authentication
curl -X POST https://fennel.network/api/v1/whiteflag/authenticate/ \
  -H "Content-Type: application/json" \
  -d '{
    "verificationMethod": "1",
    "verificationData": "https://example.org/whiteflag-auth"
  }'

# DNS verification authentication  
curl -X POST https://fennel.network/api/v1/whiteflag/authenticate/ \
  -H "Content-Type: application/json" \
  -d '{
    "verificationMethod": "2", 
    "verificationData": "whiteflag.example.org"
  }'

# Certificate-based authentication
curl -X POST https://fennel.network/api/v1/whiteflag/authenticate/ \
  -H "Content-Type: application/json" \
  -d '{
    "verificationMethod": "3",
    "verificationData": "-----BEGIN CERTIFICATE-----\nMIIC..."
  }'
```

## Verification Methods

### Method 1: URL Verification
- **verificationData**: URL pointing to authentication information
- Recipients can fetch authentication details from the URL
- Must be accessible via HTTPS for security

### Method 2: DNS Verification
- **verificationData**: Domain name containing TXT records
- Authentication info stored in DNS TXT records
- Format: `whiteflag-auth=<authentication_data>`

### Method 3: X.509 Certificate
- **verificationData**: PEM-encoded X.509 certificate
- Provides cryptographic proof of identity
- Certificate must be valid and trusted

### Method 4: Shared Secret
- **verificationData**: Pre-shared authentication token
- Both parties must know the secret in advance
- Suitable for closed group communications

## Message Structure

The generated authentication message includes:
- **messageCode**: "A" (Authentication)
- **referenceIndicator**: "0" (No reference)
- **referencedMessage**: All zeros (no previous message)
- **verificationMethod**: As provided in request
- **verificationData**: As provided in request

## Notes

- Authentication messages should be sent before other message types
- The messageHash can be referenced by subsequent messages to maintain authentication chain
- Recipients should verify the authentication data according to the specified method
- Authentication messages are typically unencrypted for public verification
- This endpoint requires the WhiteFlag CLI service to be operational
- Authentication establishes trust for all subsequent messages from the same sender
- Multiple authentication methods can be used for redundancy
