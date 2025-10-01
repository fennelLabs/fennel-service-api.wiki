# Create Self-Custodial Account

```HTTP
POST /v1/onetrust/create_self_custodial_account/
```

Creates a self-custodial blockchain account using Shamir's Secret Sharing scheme. This endpoint generates a mnemonic phrase and splits it into three shards using a 2-of-3 threshold scheme, providing enhanced security through distributed key management.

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
  "user_shard": "6162616e646f6e206162616e646f6e206162616e646f6e206162616e646f6e206162616e646f6e206162616e646f6e206162616e646f6e206162616e646f6e206162616e646f6e206162616e646f6e206162616e646f6e2061626f7574",
  "recovery_shard": "6162616e646f6e206162616e646f6e206162616e646f6e206162616e646f6e206162616e646f6e206162616e646f6e206162616e646f6e206162616e646f6e206162616e646f6e206162616e646f6e2061626f7574",
  "address": "5GrwvaEF5zXb26Fz9rcQpDWS57CtERHpNehXCPcNoHGKutQY",
  "public_key": "0x1234567890abcdef1234567890abcdef1234567890abcdef1234567890abcdef"
}
```

**Response Fields:**
- `user_shard` (string): The user's shard of the mnemonic (hex-encoded)
- `recovery_shard` (string): The recovery shard of the mnemonic (hex-encoded)
- `address` (string): The blockchain address derived from the mnemonic
- `public_key` (string): The public key associated with the account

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
  "error": "user already has an account"
}
```

**Error Conditions:**
- User already has a self-custodial account created
- Account creation attempted multiple times

## Example Usage

### Create Self-Custodial Account

```bash
curl -X POST "https://fennel.network/api/v1/onetrust/create_self_custodial_account/" \
  -H "Authorization: Token your_auth_token_here" \
  -H "Content-Type: application/json" \
  -d '{}'
```

### Success Response Example

```json
{
  "user_shard": "6162616e646f6e206162616e646f6e206162616e646f6e206162616e646f6e206162616e646f6e206162616e646f6e206162616e646f6e206162616e646f6e206162616e646f6e206162616e646f6e2061626f7574",
  "recovery_shard": "6162616e646f6e206162616e646f6e206162616e646f6e206162616e646f6e206162616e646f6e206162616e646f6e206162616e646f6e206162616e646f6e206162616e646f6e206162616e646f6e2061626f7574",
  "address": "5GrwvaEF5zXb26Fz9rcQpDWS57CtERHpNehXCPcNoHGKutQY",
  "public_key": "0x1234567890abcdef1234567890abcdef1234567890abcdef1234567890abcdef"
}
```

## Processing Flow

1. **Authentication Validation**: Verifies the provided authentication token
2. **User Identification**: Identifies the authenticated user
3. **Account Check**: Checks if user already has a self-custodial account
4. **Account Creation**: Creates or retrieves UserKeys object for the user
5. **Mnemonic Generation**: Calls Fennel subservice to generate a new mnemonic
6. **Key Splitting**: Splits the mnemonic into three shards using Shamir's Secret Sharing
7. **Shard Storage**: Stores the middle shard in the database
8. **Response**: Returns user shard, recovery shard, address, and public key

## Shamir's Secret Sharing Implementation

### Key Splitting Process
The endpoint uses Shamir's Secret Sharing with a 2-of-3 threshold:
- **Total Shards**: 3 shards are created from the mnemonic
- **Threshold**: Any 2 shards can reconstruct the original mnemonic
- **Security**: The mnemonic is never stored in complete form

### Shard Distribution
- **User Shard**: Returned to the user (must be stored securely)
- **Server Shard**: Stored in the database (middle shard)
- **Recovery Shard**: Returned to the user (backup shard)

### Cryptographic Security
- **Field Size**: Uses a large prime field (10^5) for mathematical operations
- **Random Coefficients**: Generates random coefficients for polynomial construction
- **Secure Reconstruction**: Uses Lagrange interpolation for secret reconstruction

## Use Cases

### Enhanced Security
- **Distributed Keys**: Keys are never stored in complete form
- **Threshold Security**: Requires multiple shards to reconstruct the mnemonic
- **Backup Strategy**: Provides multiple recovery options

### Self-Custody
- **User Control**: Users maintain control over their key shards
- **No Single Point of Failure**: No single entity has complete access
- **Recovery Options**: Multiple ways to recover the account

### Enterprise Applications
- **Multi-Party Security**: Suitable for enterprise key management
- **Compliance**: Meets security requirements for sensitive applications
- **Audit Trail**: Provides clear audit trail for key operations

## Error Handling

### Common Error Scenarios

#### User Already Has Account
```json
{
  "error": "user already has an account"
}
```
**Resolution**: User can only create one self-custodial account

#### Invalid Authentication Token
```json
{
  "detail": "Authentication credentials were not provided."
}
```
**Resolution**: Provide a valid authentication token

#### Subservice Unavailable
```json
{
  "error": "could not create account"
}
```
**Resolution**: Check Fennel subservice status and connectivity

## Integration Notes

### Fennel Subservice Integration
The endpoint integrates with the Fennel subservice:
- **Service Endpoint**: `/create_account`
- **Request Format**: GET request (no parameters)
- **Response Format**: JSON with mnemonic, publicKey, and address
- **Timeout**: [TIMEOUT_DURATION] for service calls

### Database Integration
- **UserKeys Model**: Stores account information in the database
- **Shard Storage**: Stores the middle shard securely
- **Account Metadata**: Stores address and public key information

### Response Format
- **Hex Encoding**: Shards are returned as hex-encoded strings
- **Complete Information**: Returns all necessary account information
- **Secure Distribution**: Distributes shards securely to the user

## Security Considerations

### Authentication & Authorization
- **Token Authentication**: All requests must include valid authentication
- **User Validation**: Only authenticated users can create accounts
- **Account Limits**: Users can only create one self-custodial account

### Key Management
- **Shard Distribution**: Shards are distributed securely
- **No Complete Storage**: The complete mnemonic is never stored
- **Threshold Security**: Requires multiple shards for reconstruction

### Data Protection
- **Secure Storage**: Shards are stored securely in the database
- **Hex Encoding**: Shards are encoded for safe transmission
- **No Logging**: Sensitive key material is not logged

## Best Practices

### Shard Management
- **Secure Storage**: Store shards in secure locations
- **Backup Strategy**: Maintain multiple backups of shards
- **Access Control**: Limit access to shard storage

### Security
- **Shard Protection**: Protect shards from unauthorized access
- **Recovery Planning**: Plan for shard recovery scenarios
- **Regular Backups**: Regularly backup shard information

### Error Handling
- **Account Validation**: Check for existing accounts before creation
- **Service Availability**: Handle subservice unavailability gracefully
- **Authentication**: Implement proper authentication error handling

## Comparison with Other Endpoints

| **Aspect** | **Create Self-Custodial Account** | **Create Account** | **Reconstruct Self-Custodial Account** |
|------------|----------------------------------|-------------------|---------------------------------------|
| **Purpose** | Create self-custodial account | Create standard account | Reconstruct self-custodial account |
| **Key Management** | Shamir's Secret Sharing | Standard mnemonic | Shard reconstruction |
| **Security** | Enhanced (distributed) | Standard | Enhanced (distributed) |
| **Use Case** | High-security applications | General use | Account recovery |

## Notes

- This endpoint creates a self-custodial account using Shamir's Secret Sharing scheme
- The mnemonic is split into 3 shards with a 2-of-3 threshold for reconstruction
- Users receive 2 shards (user_shard and recovery_shard) and must store them securely
- The server stores the middle shard in the database
- This provides enhanced security through distributed key management
- The endpoint can only be called once per user (one account per user)
- Shards are returned as hex-encoded strings for safe transmission
- The complete mnemonic is never stored in the database
- This endpoint is ideal for high-security applications requiring distributed key management
- Users must securely store their shards as they are required for account reconstruction
