# Encrypt Direct Message

```HTTP
POST /v1/crypto/dh/dm/encrypt_message/
```

Encrypts a direct message using a shared secret derived from Diffie-Hellman key exchange. This endpoint is designed for general-purpose message encryption and takes any plaintext message and a shared secret, then returns the encrypted message that can be securely transmitted to the recipient.

## Authentication

This endpoint requires authentication.

**Authentication Type**: Token Authentication  
**Required**: Valid user token  
**User Requirements**: User must be authenticated and have a valid account

## Request Body

```json
{
    "message": "Hello, this is a secret message!",
    "shared_secret": "a1b2c3d4e5f6789012345678901234567890123456789012345678901234567890"
}
```

**Request Fields:**
- `message` (string, required): The plaintext message to encrypt
- `shared_secret` (string, required): The shared secret derived from Diffie-Hellman key exchange

### Field Constraints
- **Message**: Cannot be empty, any length supported
- **Shared Secret**: Must be a valid shared secret derived from ECDH key exchange
- **Authentication**: Sender is automatically determined from the authentication token

## Response

### Success Response (200 OK)

```json
{
    "success": "message encrypted",
    "encrypted": "U2FsdGVkX1+vupppZksvRf5pq5g5XjFRlipRkwB0K1Y="
}
```

**Response Fields:**
- `success` (string): Confirmation message indicating successful encryption
- `encrypted` (string): The encrypted message (base64 encoded)

### Error Response (401 Unauthorized)

```json
{
    "detail": "Invalid token."
}
```

**Error Conditions:**
- Missing or invalid authentication token
- Expired authentication token
- User account not found or disabled

### Error Response (400 Bad Request)

```json
{
    "error": "message not encrypted"
}
```

**Error Conditions:**
- Invalid shared secret format
- Encryption service unavailable
- Invalid message format
- Cryptographic operation failed

## Example Usage

### Encrypt a Simple Message

```bash
curl -X POST https://fennel.network/api/v1/crypto/dh/dm/encrypt_message/ \
  -H "Authorization: Token your_auth_token_here" \
  -H "Content-Type: application/json" \
  -d '{
    "message": "Hello, this is a secret message!",
    "shared_secret": "a1b2c3d4e5f6789012345678901234567890123456789012345678901234567890"
  }'
```

### Success Response Example

```json
{
    "success": "message encrypted",
    "encrypted": "U2FsdGVkX1+vupppZksvRf5pq5g5XjFRlipRkwB0K1Y="
}
```

### Error Response Example

```json
{
    "error": "message not encrypted"
}
```

## Processing Flow

1. **Authentication Validation**: Verifies the provided authentication token
2. **User Identification**: Identifies the authenticated user
3. **Request Validation**: Validates the request body and required fields
4. **Encryption Service Call**: Calls the Fennel CLI service for encryption
5. **Response**: Returns the encrypted message or error details

## Encryption Process

### Cryptographic Operations
The endpoint performs the following operations:
1. **Input Validation**: Validates message and shared secret
2. **Service Communication**: Sends request to Fennel CLI encryption service
3. **AES Encryption**: Uses AES encryption with the shared secret
4. **Base64 Encoding**: Encodes the encrypted result for transmission
5. **Response**: Returns the encrypted message

### Fennel CLI Integration
The endpoint communicates with the Fennel CLI service for encryption operations:
```python
# Internal service communication for encryption
response = requests.post(
    f"{CLI_SERVICE_URL}/v1/dh_encrypt",
    json={
        "plaintext": request.data["message"],
        "shared_secret": request.data["shared_secret"],
    },
    timeout=[TIMEOUT_VALUE],
)
```

## Use Cases

### Direct Messaging
- **Secure Communication**: Encrypt private messages between users
- **Message Privacy**: Ensure message content remains confidential
- **End-to-End Encryption**: Provide secure messaging capabilities
- **Confidential Conversations**: Protect sensitive communications

### Application Integration
- **Chat Applications**: Build secure chat functionality
- **Messaging Systems**: Implement encrypted messaging features
- **Communication Tools**: Create secure communication platforms
- **Privacy-Focused Apps**: Develop privacy-oriented applications

### Security Scenarios
- **Sensitive Data**: Encrypt sensitive information before transmission
- **Confidential Communications**: Protect confidential business communications
- **Personal Privacy**: Ensure personal message privacy
- **Secure Notifications**: Send encrypted notifications and alerts

## Error Handling

### Common Error Scenarios

#### Invalid Shared Secret
```json
{
    "error": "message not encrypted"
}
```
**Resolution**: Ensure the shared secret is valid and properly derived from ECDH key exchange

#### Encryption Service Unavailable
```json
{
    "error": "message not encrypted"
}
```
**Resolution**: Check Fennel CLI service status and connectivity

#### Invalid Authentication Token
```json
{
    "detail": "Invalid token."
}
```
**Resolution**: Provide a valid authentication token

#### Missing Required Fields
```json
{
    "error": "message not encrypted"
}
```
**Resolution**: Ensure both message and shared_secret are provided

## Integration Notes

### Fennel CLI Service
The endpoint integrates with the Fennel CLI service for encryption:
- **Service Endpoint**: `/v1/dh_encrypt`
- **Request Format**: JSON with plaintext and shared_secret
- **Response Format**: Encrypted message as text
- **Timeout**: [TIMEOUT_DURATION] for service calls

### Response Format
- **Success**: Returns encrypted message with success confirmation
- **Error**: Returns appropriate error message for various failure scenarios
- **Consistent Structure**: Response follows consistent format across crypto endpoints

### Performance Considerations
- **Service Calls**: Encryption requires communication with Fennel CLI service
- **Timeout Handling**: 5-second timeout for encryption operations
- **Error Recovery**: Graceful handling of service unavailability
- **Caching**: Consider caching encrypted messages for performance

## Security Considerations

### Authentication & Authorization
- **Token Authentication**: All requests must include valid authentication
- **User Validation**: Sender is automatically determined from authentication
- **Access Control**: Users can only encrypt messages for their own use

### Cryptographic Security
- **Strong Encryption**: Uses AES encryption with shared secrets
- **Key Management**: Shared secrets are derived from secure ECDH key exchange
- **Secure Transmission**: All communication over HTTPS
- **No Key Storage**: Shared secrets are not stored, only used for encryption

### Data Protection
- **Message Privacy**: Original messages are not stored or logged
- **Encrypted Storage**: Only encrypted messages are returned
- **Secure Processing**: Encryption performed by dedicated cryptographic service
- **Error Handling**: Secure error responses without information leakage

## Best Practices

### Client Implementation
- **Error Handling**: Implement comprehensive error handling for all scenarios
- **Input Validation**: Validate message content before encryption
- **Shared Secret Management**: Securely manage shared secrets
- **Message Handling**: Handle encrypted messages securely

### Security
- **Shared Secret Security**: Keep shared secrets secure and private
- **Message Validation**: Validate message content before encryption
- **Secure Storage**: Store encrypted messages securely
- **Key Rotation**: Use fresh shared secrets for enhanced security

### Performance
- **Batch Operations**: Consider batch encryption for multiple messages
- **Caching**: Cache shared secrets to avoid repeated derivation
- **Error Recovery**: Implement retry logic for service failures
- **Monitoring**: Monitor encryption service performance

## Comparison with Other Endpoints

| **Aspect** | **Encrypt Message** | **Decrypt Message** | **Get Shared Secret** |
|------------|-------------------|-------------------|---------------------|
| **Purpose** | Encrypt plaintext message | Decrypt encrypted message | Generate shared secret |
| **Input** | Message + shared secret | Encrypted message + shared secret | Private key + public key |
| **Output** | Encrypted message | Decrypted message | Shared secret |
| **Use Case** | Message encryption | Message decryption | Key agreement |

## Notes

- This endpoint encrypts messages using shared secrets derived from ECDH key exchange
- The shared secret must be generated using the Get Shared Secret endpoint
- Encrypted messages are base64 encoded for safe transmission
- The original plaintext message is not stored or logged
- Encryption is performed by the Fennel CLI service for security
- This endpoint is essential for secure direct messaging
- Consider implementing message authentication for enhanced security
- The endpoint provides a foundation for building secure communication applications
- Use this endpoint in conjunction with Decrypt Message for complete encrypted messaging
