# Reconstruct Self-Custodial Account

```HTTP
POST /v1/onetrust/reconstruct_self_custodial_account/
```

Reconstructs a self-custodial account by combining the user's shard with the server's stored shard using Shamir's Secret Sharing reconstruction. This endpoint allows users to recover their complete mnemonic phrase for account operations.

## Authentication

This endpoint requires authentication.

**Authentication Type**: Token Authentication  
**Required**: Valid user token  
**User Requirements**: User must be authenticated and have a valid account

## Request Body

```json
{
  "user_shard": "6162616e646f6e206162616e646f6e206162616e646f6e206162616e646f6e206162616e646f6e206162616e646f6e206162616e646f6e206162616e646f6e206162616e646f6e206162616e646f6e2061626f7574"
}
```

**Request Fields:**
- `user_shard` (string, required): The user's shard of the mnemonic (hex-encoded)

### Field Constraints
- **User Shard**: Must be a valid hex-encoded string representing the user's shard
- **Shard Format**: Must be the same format as returned by create_self_custodial_account

## Response

### Success Response (200 OK)

```json
{
  "mnemonic": "abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon about"
}
```

**Response Fields:**
- `mnemonic` (string): The complete reconstructed mnemonic phrase

### Error Response (401 Unauthorized)

```json
{
  "detail": "Authentication credentials were not provided."
}
```

**Error Conditions:**
- Missing or invalid authentication token
- Expired authentication token
- User account not found or disabled

### Error Response (400 Bad Request)

```json
{
  "error": "could not reconstruct mnemonic"
}
```

**Error Conditions:**
- Invalid user shard format
- Shard reconstruction failed
- User does not have a self-custodial account

### Error Response (404 Not Found)

```json
{
  "detail": "Not found."
}
```

**Error Conditions:**
- User does not have a self-custodial account
- Server shard not found in database

## Example Usage

### Reconstruct Self-Custodial Account

```bash
curl -X POST "https://fennel.network/api/v1/onetrust/reconstruct_self_custodial_account/" \
  -H "Authorization: Token your_auth_token_here" \
  -H "Content-Type: application/json" \
  -d '{
    "user_shard": "6162616e646f6e206162616e646f6e206162616e646f6e206162616e646f6e206162616e646f6e206162616e646f6e206162616e646f6e206162616e646f6e206162616e646f6e206162616e646f6e2061626f7574"
  }'
```

### Success Response Example

```json
{
  "mnemonic": "abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon about"
}
```

### Error Response Example

```json
{
  "error": "could not reconstruct mnemonic"
}
```

## Processing Flow

1. **Authentication Validation**: Verifies the provided authentication token
2. **User Identification**: Identifies the authenticated user
3. **Account Retrieval**: Retrieves the user's self-custodial account from database
4. **Shard Validation**: Validates the provided user shard format
5. **Shard Reconstruction**: Combines user shard with server shard using Shamir's Secret Sharing
6. **Mnemonic Generation**: Reconstructs the complete mnemonic phrase
7. **Response**: Returns the reconstructed mnemonic

## Shamir's Secret Sharing Reconstruction

### Reconstruction Process
The endpoint uses Shamir's Secret Sharing reconstruction:
- **Shard Combination**: Combines user shard with server shard
- **Lagrange Interpolation**: Uses mathematical interpolation to reconstruct the secret
- **Threshold Requirement**: Requires exactly 2 shards (user + server) for reconstruction

### Mathematical Process
- **Polynomial Reconstruction**: Reconstructs the original polynomial coefficients
- **Secret Recovery**: Recovers the original mnemonic from the polynomial
- **Word Conversion**: Converts reconstructed integers back to mnemonic words

### Security Considerations
- **Threshold Security**: Requires both user and server shards
- **No Single Point of Failure**: Neither shard alone can reconstruct the mnemonic
- **Secure Reconstruction**: Reconstruction is performed securely in memory

## Use Cases

### Account Recovery
- **Lost Access**: Recover access to self-custodial accounts
- **Shard Recovery**: Reconstruct mnemonic from stored shards
- **Account Restoration**: Restore account functionality

### Key Management
- **Mnemonic Access**: Access the complete mnemonic for operations
- **Account Operations**: Perform operations requiring the full mnemonic
- **Backup Verification**: Verify that shards can reconstruct the mnemonic

### Security Operations
- **Shard Validation**: Validate that shards are correct
- **Account Verification**: Verify account ownership
- **Recovery Testing**: Test recovery procedures

## Error Handling

### Common Error Scenarios

#### Invalid User Shard
```json
{
  "error": "could not reconstruct mnemonic"
}
```
**Resolution**: Ensure the user shard is correctly formatted and from the same account

#### No Self-Custodial Account
```json
{
  "detail": "Not found."
}
```
**Resolution**: User must first create a self-custodial account

#### Shard Mismatch
```json
{
  "error": "could not reconstruct mnemonic"
}
```
**Resolution**: Ensure the user shard matches the account being reconstructed

## Integration Notes

### Database Integration
- **UserKeys Lookup**: Retrieves user's self-custodial account information
- **Shard Storage**: Accesses the server-stored shard
- **Account Validation**: Validates that the account exists

### Cryptographic Operations
- **Shard Processing**: Processes hex-encoded shards
- **Reconstruction Algorithm**: Uses Shamir's Secret Sharing reconstruction
- **Mnemonic Generation**: Generates the complete mnemonic phrase

### Response Format
- **Complete Mnemonic**: Returns the full 12-word mnemonic phrase
- **Secure Transmission**: Mnemonic is transmitted securely
- **No Storage**: The reconstructed mnemonic is not stored

## Security Considerations

### Authentication & Authorization
- **Token Authentication**: All requests must include valid authentication
- **User Validation**: Only the account owner can reconstruct their mnemonic
- **Account Verification**: Verifies that the user owns the self-custodial account

### Key Management
- **Shard Security**: Requires both user and server shards
- **Threshold Security**: Neither shard alone can reconstruct the mnemonic
- **Secure Reconstruction**: Reconstruction is performed securely

### Data Protection
- **No Mnemonic Storage**: The reconstructed mnemonic is not stored
- **Secure Transmission**: Mnemonic is transmitted securely
- **Memory Security**: Mnemonic is handled securely in memory

## Best Practices

### Shard Management
- **Secure Storage**: Store user shards securely
- **Shard Validation**: Validate shards before reconstruction
- **Backup Strategy**: Maintain multiple backups of shards

### Security
- **Shard Protection**: Protect shards from unauthorized access
- **Recovery Planning**: Plan for shard recovery scenarios
- **Regular Testing**: Regularly test reconstruction procedures

### Error Handling
- **Shard Validation**: Validate shard format before reconstruction
- **Account Verification**: Verify account ownership
- **Recovery Testing**: Test recovery procedures regularly

## Comparison with Other Endpoints

| **Aspect** | **Reconstruct Self-Custodial Account** | **Create Self-Custodial Account** | **Download Self-Custodial Account** |
|------------|---------------------------------------|----------------------------------|-----------------------------------|
| **Purpose** | Reconstruct mnemonic from shards | Create new self-custodial account | Download account data |
| **Input** | User shard | Not required | User shard |
| **Output** | Complete mnemonic | Account shards and info | Account JSON data |
| **Use Case** | Account recovery | Account creation | Account backup |

## Notes

- This endpoint reconstructs a self-custodial account mnemonic from shards
- Requires the user's shard combined with the server's stored shard
- Uses Shamir's Secret Sharing reconstruction with 2-of-3 threshold
- The reconstructed mnemonic is not stored and must be used immediately
- This endpoint is essential for account recovery and key management
- Users must securely store their shards as they are required for reconstruction
- The endpoint validates that the user owns the self-custodial account
- Reconstruction is performed securely using mathematical interpolation
- The complete mnemonic is returned for immediate use in account operations
- This endpoint provides the foundation for self-custodial account recovery
