# Decrypt Direct Message

```HTTP
POST /v1/crypto/dh/dm/decrypt_message/
```

Decrypts an encrypted direct message using a shared secret derived from Diffie-Hellman key exchange. This endpoint is designed for general-purpose message decryption and takes an encrypted message and the corresponding shared secret, then returns the original plaintext message.

## Authentication

This endpoint requires authentication.

**Authentication Type**: Token Authentication  
**Required**: Valid user token  
**User Requirements**: User must be authenticated and have a valid account

## Request Body

```json
{
    "message": "U2FsdGVkX1+vupppZksvRf5pq5g5XjFRlipRkwB0K1Y=",
    "shared_secret": "a1b2c3d4e5f6789012345678901234567890123456789012345678901234567890"
}
```

**Request Fields:**
- `message` (string, required): The encrypted message to decrypt (base64 encoded)
- `shared_secret` (string, required): The shared secret used to encrypt the message

### Field Constraints
- **Message**: Must be a valid base64 encoded encrypted message
- **Shared Secret**: Must be the same shared secret used for encryption
- **Authentication**: User is automatically determined from the authentication token

## Response

### Success Response (200 OK)

```json
{
    "success": "message decrypted",
    "decrypted": "Hello, this is a secret message!"
}
```

**Response Fields:**
- `success` (string): Confirmation message indicating successful decryption
- `decrypted` (string): The original plaintext message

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
    "error": "message not decrypted"
}
```

**Error Conditions:**
- Invalid shared secret
- Corrupted or invalid encrypted message
- Decryption service unavailable
- Cryptographic operation failed

## Example Usage

### Decrypt an Encrypted Message

```bash
curl -X POST https://fennel.network/api/v1/crypto/dh/dm/decrypt_message/ \
  -H "Authorization: Token your_auth_token_here" \
  -H "Content-Type: application/json" \
  -d '{
    "message": "U2FsdGVkX1+vupppZksvRf5pq5g5XjFRlipRkwB0K1Y=",
    "shared_secret": "a1b2c3d4e5f6789012345678901234567890123456789012345678901234567890"
  }'
```

### Success Response Example

```json
{
    "success": "message decrypted",
    "decrypted": "Hello, this is a secret message!"
}
```

### Error Response Example

```json
{
    "error": "message not decrypted"
}
```

## Processing Flow

1. **Authentication Validation**: Verifies the provided authentication token
2. **User Identification**: Identifies the authenticated user
3. **Request Validation**: Validates the request body and required fields
4. **Decryption Service Call**: Calls the Fennel CLI service for decryption
5. **Response**: Returns the decrypted message or error details

## Decryption Process

### Cryptographic Operations
The endpoint performs the following operations:
1. **Input Validation**: Validates encrypted message and shared secret
2. **Service Communication**: Sends request to Fennel CLI decryption service
3. **AES Decryption**: Uses AES decryption with the shared secret
4. **Plaintext Recovery**: Recovers the original plaintext message
5. **Response**: Returns the decrypted message

### Fennel CLI Integration
The endpoint communicates with the Fennel CLI service for decryption operations:
```python
# Internal service communication for decryption
response = requests.post(
    f"{CLI_SERVICE_URL}/v1/dh_decrypt",
    json={
        "ciphertext": request.data["message"],
        "shared_secret": request.data["shared_secret"],
    },
    timeout=[TIMEOUT_VALUE],
)
```

## Use Cases

### Direct Messaging
- **Message Reception**: Decrypt messages received from other users
- **Secure Communication**: Read encrypted private messages
- **End-to-End Encryption**: Complete the encrypted messaging cycle
- **Confidential Conversations**: Access protected communications

### Application Integration
- **Chat Applications**: Decrypt messages in secure chat systems
- **Messaging Systems**: Process encrypted messages in messaging platforms
- **Communication Tools**: Handle encrypted communications
- **Privacy-Focused Apps**: Decrypt messages in privacy-oriented applications

### Security Scenarios
- **Sensitive Data**: Decrypt sensitive information after secure transmission
- **Confidential Communications**: Access confidential business communications
- **Personal Privacy**: Read personal messages securely
- **Secure Notifications**: Decrypt encrypted notifications and alerts

## Error Handling

### Common Error Scenarios

#### Invalid Shared Secret
```json
{
    "error": "message not decrypted"
}
```
**Resolution**: Ensure the shared secret matches the one used for encryption

#### Corrupted Encrypted Message
```json
{
    "error": "message not decrypted"
}
```
**Resolution**: Verify the encrypted message is complete and properly formatted

#### Decryption Service Unavailable
```json
{
    "error": "message not decrypted"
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

## Integration Notes

### Fennel CLI Service
The endpoint integrates with the Fennel CLI service for decryption:
- **Service Endpoint**: `/v1/dh_decrypt`
- **Request Format**: JSON with ciphertext and shared_secret
- **Response Format**: Decrypted message as text
- **Timeout**: [TIMEOUT_DURATION] for service calls

### Response Format
- **Success**: Returns decrypted message with success confirmation
- **Error**: Returns appropriate error message for various failure scenarios
- **Consistent Structure**: Response follows consistent format across crypto endpoints

### Performance Considerations
- **Service Calls**: Decryption requires communication with Fennel CLI service
- **Timeout Handling**: 5-second timeout for decryption operations
- **Error Recovery**: Graceful handling of service unavailability
- **Caching**: Consider caching decrypted messages for performance

## Security Considerations

### Authentication & Authorization
- **Token Authentication**: All requests must include valid authentication
- **User Validation**: User is automatically determined from authentication
- **Access Control**: Users can only decrypt messages they have access to

### Cryptographic Security
- **Strong Decryption**: Uses AES decryption with shared secrets
- **Key Management**: Shared secrets must match those used for encryption
- **Secure Transmission**: All communication over HTTPS
- **No Key Storage**: Shared secrets are not stored, only used for decryption

### Data Protection
- **Message Privacy**: Decrypted messages are not stored or logged
- **Secure Processing**: Decryption performed by dedicated cryptographic service
- **Error Handling**: Secure error responses without information leakage
- **Access Control**: Only authorized users can decrypt messages

## Best Practices

### Client Implementation
- **Error Handling**: Implement comprehensive error handling for all scenarios
- **Input Validation**: Validate encrypted message format before decryption
- **Shared Secret Management**: Securely manage shared secrets
- **Message Handling**: Handle decrypted messages securely

### Security
- **Shared Secret Security**: Keep shared secrets secure and private
- **Message Validation**: Validate encrypted message format
- **Secure Storage**: Store decrypted messages securely
- **Key Rotation**: Use fresh shared secrets for enhanced security

### Performance
- **Batch Operations**: Consider batch decryption for multiple messages
- **Caching**: Cache shared secrets to avoid repeated derivation
- **Error Recovery**: Implement retry logic for service failures
- **Monitoring**: Monitor decryption service performance

## Comparison with Other Endpoints

| **Aspect** | **Decrypt Message** | **Encrypt Message** | **Get Shared Secret** |
|------------|-------------------|-------------------|---------------------|
| **Purpose** | Decrypt encrypted message | Encrypt plaintext message | Generate shared secret |
| **Input** | Encrypted message + shared secret | Message + shared secret | Private key + public key |
| **Output** | Decrypted message | Encrypted message | Shared secret |
| **Use Case** | Message decryption | Message encryption | Key agreement |

## Notes

- This endpoint decrypts messages using shared secrets derived from ECDH key exchange
- The shared secret must be the same one used for encryption
- Encrypted messages are expected to be base64 encoded
- The decrypted plaintext message is returned in the response
- Decryption is performed by the Fennel CLI service for security
- This endpoint is essential for secure direct messaging
- Consider implementing message authentication for enhanced security
- The endpoint provides a foundation for building secure communication applications
- Use this endpoint in conjunction with Encrypt Message for complete encrypted messaging
- Ensure the shared secret is securely managed and not exposed in logs or error messages
