# WhiteFlag Discontinue Authentication

```HTTP
POST /v1/whiteflag/discontinue_authentication/
```

Creates a WhiteFlag message to discontinue a previous authentication. This allows senders to revoke or update their authentication credentials, signaling to recipients that previous authentication should no longer be trusted.

## Authentication

This endpoint does not require API authentication.

## Request Body

```json
{
  "referencedMessage": "string",
  "verificationMethod": "string", 
  "verificationData": "string"
}
```

### Parameters

- **referencedMessage** (string, required): Hash of the authentication message being discontinued (64-character hex)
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
  "encoded": "574631000041400000000000000000000000000000000000000000000000000000000000",
  "messageHash": "b2c3d4e5f6789012345678901234567890abcdef1234567890abcdef12345678"
}
```

### Error Response (400 Bad Request)

```json
{
  "error": "Invalid discontinuation data",
  "details": "Referenced message hash must be 64 hexadecimal characters"
}
```

## Example Usage

```bash
# Discontinue URL-based authentication
curl -X POST https://fennel.network/api/v1/whiteflag/discontinue_authentication/ \
  -H "Content-Type: application/json" \
  -d '{
    "referencedMessage": "a1b2c3d4e5f6789012345678901234567890abcdef1234567890abcdef123456",
    "verificationMethod": "1",
    "verificationData": "https://example.org/whiteflag-auth-revoked"
  }'

# Discontinue certificate-based authentication
curl -X POST https://fennel.network/api/v1/whiteflag/discontinue_authentication/ \
  -H "Content-Type: application/json" \
  -d '{
    "referencedMessage": "c3d4e5f6789012345678901234567890abcdef1234567890abcdef123456789a",
    "verificationMethod": "3",
    "verificationData": "-----BEGIN CERTIFICATE-----\nMIIC..."
  }'
```

## Use Cases

### Authentication Revocation
- Credentials have been compromised
- Organization changes authentication method
- Certificate has expired or been revoked

### Authentication Update
- New verification data available
- Improved authentication method adopted  
- Organizational changes require new credentials

### Security Incidents
- Suspected unauthorized use of credentials
- Proactive security measure during incidents
- Response to discovered vulnerabilities

## Message Structure

The generated discontinuation message includes:
- **messageCode**: "A" (Authentication)
- **referenceIndicator**: "4" (Discontinuation reference)
- **referencedMessage**: Hash of the authentication being discontinued
- **verificationMethod**: As provided in request
- **verificationData**: As provided in request

## Verification Methods

Same as authentication messages:

### Method 1: URL Verification
- Point to a URL confirming the discontinuation
- Should explain reason for discontinuation if appropriate

### Method 2: DNS Verification  
- Update DNS TXT records to reflect discontinuation
- May include new authentication information

### Method 3: X.509 Certificate
- Use valid certificate to sign discontinuation
- Certificate should still be trusted at time of discontinuation

### Method 4: Shared Secret
- Use the same shared secret to prove authority to discontinue
- Recipients should stop trusting the discontinued authentication

## Notes

- Recipients should immediately stop trusting the referenced authentication
- The discontinuation message itself should be authenticated using valid credentials
- This creates an authentication chain: original → discontinuation → new authentication (if any)
- Discontinuation messages are typically unencrypted for public notification
- The messageHash can be used to reference this discontinuation in future messages
- This endpoint requires the WhiteFlag CLI service to be operational
- Recipients should verify the discontinuation using the same method as the original authentication
