# Download Self-Custodial Account as JSON

```HTTP
POST /v1/onetrust/download_self_custodial_account_as_json/
```

Downloads a self-custodial account's complete information as a JSON object. This endpoint reconstructs the mnemonic from shards and retrieves the full account data from the Fennel subservice, providing comprehensive account information for backup, migration, or integration purposes.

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
  "mnemonic": "abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon about",
  "address": "5GrwvaEF5zXb26Fz9rcQpDWS57CtERHpNehXCPcNoHGKutQY",
  "balance": 1000000000000,
  "nonce": 0,
  "account_type": "sr25519",
  "created_at": "2024-01-15T10:30:00Z",
  "last_updated": "2024-01-15T14:22:33Z"
}
```

**Response Fields:**
- `mnemonic` (string): The complete reconstructed mnemonic phrase
- `address` (string): The blockchain address derived from the mnemonic
- `balance` (integer): Current account balance in the smallest unit
- `nonce` (integer): Current transaction nonce
- `account_type` (string): Type of cryptographic account (e.g., "sr25519")
- `created_at` (string): When the account was created (ISO 8601 format)
- `last_updated` (string): When the account was last updated (ISO 8601 format)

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
  "error": "account data unavailable"
}
```

**Error Conditions:**
- Invalid user shard format
- Shard reconstruction failed
- Fennel subservice is unavailable
- Account data cannot be retrieved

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

### Download Self-Custodial Account Information

```bash
curl -X POST "https://fennel.network/api/v1/onetrust/download_self_custodial_account_as_json/" \
  -H "Authorization: Token your_auth_token_here" \
  -H "Content-Type: application/json" \
  -d '{
    "user_shard": "6162616e646f6e206162616e646f6e206162616e646f6e206162616e646f6e206162616e646f6e206162616e646f6e206162616e646f6e206162616e646f6e206162616e646f6e206162616e646f6e2061626f7574"
  }'
```

### Success Response Example

```json
{
  "mnemonic": "abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon about",
  "address": "5GrwvaEF5zXb26Fz9rcQpDWS57CtERHpNehXCPcNoHGKutQY",
  "balance": 1000000000000,
  "nonce": 0,
  "account_type": "sr25519",
  "created_at": "2024-01-15T10:30:00Z",
  "last_updated": "2024-01-15T14:22:33Z"
}
```

### Error Response Example

```json
{
  "error": "account data unavailable"
}
```

## Processing Flow

1. **Authentication Validation**: Verifies the provided authentication token
2. **User Identification**: Identifies the authenticated user
3. **Account Retrieval**: Retrieves the user's self-custodial account from database
4. **Shard Validation**: Validates the provided user shard format
5. **Shard Reconstruction**: Combines user shard with server shard using Shamir's Secret Sharing
6. **Mnemonic Generation**: Reconstructs the complete mnemonic phrase
7. **Subservice Call**: Calls Fennel subservice to get account JSON data
8. **Response**: Returns the complete account information as JSON

## Account Data Structure

### Core Account Information
- **Mnemonic**: The complete 12-word mnemonic phrase
- **Address**: The blockchain address derived from the mnemonic
- **Balance**: Current account balance in the smallest unit
- **Nonce**: Current transaction nonce for the account

### Account Metadata
- **Account Type**: The type of cryptographic account (typically "sr25519")
- **Creation Timestamp**: When the account was first created
- **Last Updated**: When the account information was last updated

### Security Information
- **Mnemonic Security**: The mnemonic is the master key for the account
- **Address Derivation**: The address is derived from the mnemonic
- **Balance Information**: Current balance and transaction history

## Use Cases

### Account Backup
- **Data Backup**: Create backups of self-custodial account information
- **Recovery Preparation**: Prepare for account recovery scenarios
- **Data Preservation**: Preserve account data for long-term storage

### Account Migration
- **System Migration**: Migrate self-custodial accounts between systems
- **Platform Transfer**: Transfer accounts to different platforms
- **Data Portability**: Enable account data portability

### Integration Scenarios
- **External Integration**: Integrate account data with external systems
- **Wallet Integration**: Import account data into external wallets
- **Development Testing**: Use account data for development and testing

## Error Handling

### Common Error Scenarios

#### Invalid User Shard
```json
{
  "error": "account data unavailable"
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

#### Subservice Unavailable
```json
{
  "error": "account data unavailable"
}
```
**Resolution**: Check Fennel subservice status and connectivity

## Integration Notes

### Fennel Subservice Integration
The endpoint integrates with the Fennel subservice:
- **Service Endpoint**: `/download_account_as_json`
- **Request Format**: POST with mnemonic in data payload
- **Response Format**: Complete account JSON data
- **Timeout**: [TIMEOUT_DURATION] for service calls

### Database Integration
- **UserKeys Lookup**: Retrieves user's self-custodial account information
- **Shard Storage**: Accesses the server-stored shard
- **Account Validation**: Validates that the account exists

### Shamir's Secret Sharing
- **Shard Reconstruction**: Reconstructs mnemonic from user and server shards
- **Threshold Security**: Requires both shards for reconstruction
- **Secure Processing**: Handles shards securely in memory

## Security Considerations

### Authentication & Authorization
- **Token Authentication**: All requests must include valid authentication
- **User Validation**: Only the account owner can download their account data
- **Account Verification**: Verifies that the user owns the self-custodial account

### Key Management
- **Shard Security**: Requires both user and server shards
- **Threshold Security**: Neither shard alone can reconstruct the mnemonic
- **Secure Reconstruction**: Reconstruction is performed securely

### Data Protection
- **Complete Data**: Returns all available account information
- **Secure Transmission**: Account data is transmitted securely
- **No Storage**: The reconstructed mnemonic is not stored

## Best Practices

### Shard Management
- **Secure Storage**: Store user shards securely
- **Shard Validation**: Validate shards before reconstruction
- **Backup Strategy**: Maintain multiple backups of shards

### Security
- **Shard Protection**: Protect shards from unauthorized access
- **Data Handling**: Handle downloaded account data securely
- **Recovery Planning**: Plan for account recovery scenarios

### Error Handling
- **Shard Validation**: Validate shard format before reconstruction
- **Service Availability**: Handle subservice unavailability gracefully
- **Account Verification**: Verify account ownership

## Comparison with Other Endpoints

| **Aspect** | **Download Self-Custodial Account** | **Reconstruct Self-Custodial Account** | **Download Account as JSON** |
|------------|-----------------------------------|---------------------------------------|----------------------------|
| **Purpose** | Download complete account data | Reconstruct mnemonic only | Download standard account data |
| **Input** | User shard | User shard | Not required |
| **Output** | Complete account JSON | Complete mnemonic | Complete account JSON |
| **Use Case** | Account backup/migration | Account recovery | Account backup/migration |

## Notes

- This endpoint downloads the complete self-custodial account information as a JSON object
- Requires the user's shard to reconstruct the mnemonic for account access
- The response includes the complete mnemonic phrase and all account metadata
- Uses Shamir's Secret Sharing reconstruction with 2-of-3 threshold
- The endpoint integrates with the Fennel subservice for account data retrieval
- This endpoint is useful for account backup, migration, and integration scenarios
- The reconstructed mnemonic is not stored and is only used for the subservice call
- Users must securely store their shards as they are required for account access
- The endpoint provides a complete account snapshot for external system integration
- Account data should be handled with appropriate security and privacy measures
