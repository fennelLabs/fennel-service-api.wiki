# Get My Keypair

```HTTP
POST /v1/crypto/dh/get_my_keypair/
```

Retrieves the authenticated user's Diffie-Hellman keypair. This endpoint returns both the public and private keys associated with the authenticated user's account, enabling secure key exchange and message encryption.

## Authentication

This endpoint requires authentication.

**Authentication Type**: Token Authentication  
**Required**: Valid user token  
**User Requirements**: User must be authenticated and have a valid account

## Request Body

This endpoint does not require a request body.

## Response

### Success Response (200 OK)

```json
{
    "success": "keypair retrieved",
    "public_key": "04a1b2c3d4e5f678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789",
    "private_key": "1234567890abcdef1234567890abcdef1234567890abcdef1234567890abcdef"
}
```

**Response Fields:**
- `success` (string): Confirmation message indicating successful keypair retrieval
- `public_key` (string): The user's Diffie-Hellman public key (hexadecimal format)
- `private_key` (string): The user's Diffie-Hellman private key (hexadecimal format)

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

### Error Response (404 Not Found)

```json
{
    "error": "no keypair exists for user"
}
```

**Error Conditions:**
- User has not generated a keypair yet
- Keypair has been deleted or corrupted
- User account exists but no keys are associated

## Example Usage

### Retrieve My Keypair

```bash
curl -X POST https://fennel.network/api/v1/crypto/dh/get_my_keypair/ \
  -H "Authorization: Token your_auth_token_here" \
  -H "Content-Type: application/json" \
  -d '{}'
```

### Success Response Example

```json
{
    "success": "keypair retrieved",
    "public_key": "04a1b2c3d4e5f678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789",
    "private_key": "1234567890abcdef1234567890abcdef1234567890abcdef1234567890abcdef"
}
```

### Error Response Example

```json
{
    "error": "no keypair exists for user"
}
```

## Processing Flow

1. **Authentication Validation**: Verifies the provided authentication token
2. **User Identification**: Identifies the authenticated user
3. **Keypair Lookup**: Queries the database for the user's keypair
4. **Key Retrieval**: Retrieves both public and private keys
5. **Response**: Returns the keypair or appropriate error message

## Key Format

### Public Key Format
- **Type**: Elliptic Curve Diffie-Hellman (ECDH) public key
- **Format**: Hexadecimal string
- **Length**: 130 characters (65 bytes)
- **Prefix**: "04" indicating uncompressed point format
- **Usage**: Shared with other users for key exchange

### Private Key Format
- **Type**: ECDH private key
- **Format**: Hexadecimal string
- **Length**: 64 characters (32 bytes)
- **Security**: Must be kept secret and never shared
- **Usage**: Used with partner's public key to generate shared secrets

## Use Cases

### Key Exchange
- **Share Public Key**: Provide your public key to other users
- **Establish Communication**: Set up secure communication channels
- **Key Verification**: Verify your keypair is properly stored
- **Backup Verification**: Confirm keypair backup integrity

### Message Encryption Setup
- **Shared Secret Generation**: Use with partner's public key to create shared secrets
- **Encryption Preparation**: Prepare for encrypted messaging
- **Key Management**: Manage your cryptographic keys
- **Security Auditing**: Verify your keypair status

### Integration Scenarios
- **Application Integration**: Retrieve keys for application use
- **Key Synchronization**: Sync keys across multiple devices
- **Backup Operations**: Verify keypair for backup purposes
- **Security Monitoring**: Monitor keypair status and integrity

## Error Handling

### Common Error Scenarios

#### No Keypair Exists
```json
{
    "error": "no keypair exists for user"
}
```
**Resolution**: Generate a new keypair using the Generate Keypair endpoint

#### Invalid Authentication Token
```json
{
    "detail": "Invalid token."
}
```
**Resolution**: Provide a valid authentication token

#### User Account Issues
```json
{
    "detail": "Invalid token."
}
```
**Resolution**: Ensure the user account exists and is active

## Integration Notes

### Database Integration
The endpoint performs database operations to retrieve user keypairs:
```python
# Database operations for keypair retrieval
keypair_exists = UserKeys.objects.filter(user=request.user).exists()
user_keypair = UserKeys.objects.get(user=request.user)
```

### Response Format
- **Success**: Returns keypair with both public and private keys
- **Error**: Returns appropriate error message for different failure scenarios
- **Consistent Structure**: Response follows consistent format across all crypto endpoints

### Performance Considerations
- **Database Indexing**: Ensure proper indexing on user field for fast key retrieval
- **Key Caching**: Consider caching frequently accessed keypairs
- **Response Size**: Keypairs are relatively small and efficient to transmit

## Security Considerations

### Access Control
- **User Isolation**: Users can only access their own keypairs
- **Authentication Required**: All requests must include valid authentication
- **Token Validation**: Authentication tokens are validated on every request
- **Private Key Protection**: Private keys are only accessible to the key owner

### Data Privacy
- **Key Privacy**: Private keys are never shared or exposed to other users
- **Secure Storage**: Keys are stored securely in the database
- **Secure Transmission**: All communication over HTTPS
- **No Key Logging**: Keys are not logged in application logs

### Best Practices
- **Key Rotation**: Regularly generate new keypairs for enhanced security
- **Secure Storage**: Store private keys securely on client side
- **Key Backup**: Implement secure key backup strategies
- **Access Control**: Limit access to private keys to authorized applications only

## Best Practices

### Client Implementation
- **Error Handling**: Implement proper error handling for all scenarios
- **Key Storage**: Store private keys securely on the client side
- **Key Validation**: Validate key format before use
- **Security**: Never log or expose private keys in client applications

### Key Management
- **Regular Rotation**: Generate new keypairs periodically
- **Secure Backup**: Implement secure key backup mechanisms
- **Key Verification**: Verify keypair integrity regularly
- **Access Control**: Limit access to private keys

### Security
- **Private Key Protection**: Never share private keys
- **Secure Transmission**: Always use HTTPS for key transmission
- **Key Validation**: Validate key format and integrity
- **Audit Logging**: Log key access for security auditing

## Comparison with Other Endpoints

| **Aspect** | **Get My Keypair** | **Generate Keypair** | **Get Shared Secret** |
|------------|-------------------|---------------------|----------------------|
| **Purpose** | Retrieve existing keypair | Create new keypair | Generate shared secret |
| **Request Body** | Not required | Not required | Requires secret and public keys |
| **Response** | Returns keypair | Returns new keypair | Returns shared secret |
| **Use Case** | Key retrieval | Key generation | Key agreement |

## Notes

- This endpoint retrieves existing keypairs, it does not generate new ones
- Both public and private keys are returned in the response
- The private key should be kept secret and never shared
- The public key can be shared with other users for key exchange
- If no keypair exists, use the Generate Keypair endpoint first
- Keys are stored securely in the database and associated with the user account
- This endpoint is essential for establishing secure communication channels
- Consider implementing key rotation policies for enhanced security
- The endpoint provides a foundation for secure messaging and WhiteFlag integration
