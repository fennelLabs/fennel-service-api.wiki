# Download Account as JSON

```HTTP
POST /v1/fennel/download_account_as_json/
```

Downloads the user's blockchain account information as a JSON object. This endpoint allows users to retrieve their complete account data including mnemonic, address, and other account details for backup, migration, or integration purposes.

## Authentication

This endpoint requires authentication.

**Authentication Type**: Token Authentication  
**Required**: Valid user token  
**User Requirements**: User must be authenticated, have a valid account, and have a mnemonic created

## Request Body

This endpoint does not require a request body.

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
- `mnemonic` (string): The 12-word mnemonic phrase for the account
- `address` (string): The blockchain address of the account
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
- User does not have a mnemonic created
- Fennel subservice is unavailable
- Account data cannot be retrieved

## Example Usage

### Download Account Information

```bash
curl -X POST "https://fennel.network/api/v1/fennel/download_account_as_json/" \
  -H "Authorization: Token your_auth_token_here" \
  -H "Content-Type: application/json" \
  -d '{}'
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
3. **Mnemonic Validation**: Ensures user has a mnemonic created
4. **Account Retrieval**: Retrieves user's account information from database
5. **Subservice Call**: Calls Fennel subservice to get account JSON data
6. **Response**: Returns the complete account information as JSON

## Account Data Structure

### Core Account Information
- **Mnemonic**: The 12-word mnemonic phrase used to derive the account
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
- **Data Backup**: Create backups of account information
- **Recovery Preparation**: Prepare for account recovery scenarios
- **Data Preservation**: Preserve account data for long-term storage

### Account Migration
- **System Migration**: Migrate accounts between systems
- **Platform Transfer**: Transfer accounts to different platforms
- **Data Portability**: Enable account data portability

### Integration Scenarios
- **External Integration**: Integrate account data with external systems
- **Wallet Integration**: Import account data into external wallets
- **Development Testing**: Use account data for development and testing

## Error Handling

### Common Error Scenarios

#### No Mnemonic Created
```json
{
  "error": "account data unavailable"
}
```
**Resolution**: Ensure the user has created a mnemonic using the create_account endpoint

#### Subservice Unavailable
```json
{
  "error": "account data unavailable"
}
```
**Resolution**: Check Fennel subservice status and connectivity

#### Invalid Authentication Token
```json
{
  "detail": "Authentication credentials were not provided."
}
```
**Resolution**: Provide a valid authentication token

## Integration Notes

### Fennel Subservice Integration
The endpoint integrates with the Fennel subservice:
- **Service Endpoint**: `/download_account_as_json`
- **Request Format**: POST with mnemonic in data payload
- **Response Format**: Complete account JSON data
- **Timeout**: [TIMEOUT_DURATION] for service calls

### Database Integration
- **User Lookup**: Retrieves user's account information from database
- **Mnemonic Access**: Accesses the user's stored mnemonic
- **Account Validation**: Validates that the user has an account

### Response Format
- **Complete Data**: Returns all available account information
- **JSON Structure**: Well-structured JSON for easy parsing
- **Consistent Format**: Follows consistent format across account endpoints

## Security Considerations

### Authentication & Authorization
- **Token Authentication**: All requests must include valid authentication
- **Mnemonic Requirement**: User must have a mnemonic created
- **User Validation**: Only authenticated users can download their account data

### Data Protection
- **Mnemonic Security**: The mnemonic is the master key and should be protected
- **Account Privacy**: Only the account owner can download their account data
- **Secure Transmission**: All communication over HTTPS

### Best Practices
- **Secure Storage**: Store downloaded account data securely
- **Access Control**: Limit access to downloaded account data
- **Data Handling**: Handle account data with appropriate security measures

## Best Practices

### Account Management
- **Regular Backups**: Regularly backup account information
- **Secure Storage**: Store account data in secure locations
- **Access Control**: Implement proper access control for account data

### Security
- **Mnemonic Protection**: Protect the mnemonic phrase at all times
- **Data Encryption**: Encrypt account data when storing
- **Secure Transmission**: Always use HTTPS for account data transmission

### Error Handling
- **Service Availability**: Handle subservice unavailability gracefully
- **Authentication**: Implement proper authentication error handling
- **Data Validation**: Validate downloaded account data

## Comparison with Other Endpoints

| **Aspect** | **Download Account as JSON** | **Get Address** | **Get Account Balance** |
|------------|----------------------------|-----------------|------------------------|
| **Purpose** | Download complete account data | Get account address | Get account balance |
| **Input** | Not required | Not required | Not required |
| **Output** | Complete account JSON | Account address | Account balance |
| **Use Case** | Account backup/migration | Address retrieval | Balance checking |

## Notes

- This endpoint downloads the complete account information as a JSON object
- The response includes the mnemonic phrase, which is the master key for the account
- The endpoint requires a mnemonic to be created for the user
- Account data is retrieved from the Fennel subservice for accuracy
- The mnemonic phrase should be protected and stored securely
- This endpoint is useful for account backup, migration, and integration scenarios
- The response includes all available account metadata and information
- Consider implementing proper security measures when handling downloaded account data
- The endpoint provides a complete account snapshot for external system integration
- Account data should be handled with appropriate security and privacy measures
