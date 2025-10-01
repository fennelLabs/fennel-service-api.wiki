# Get Self-Custodial Account Address

```HTTP
POST /v1/onetrust/get_self_custodial_account_address/
```

Retrieves the blockchain address for a self-custodial account by providing the complete mnemonic phrase. This endpoint allows users to get the address associated with a mnemonic without needing to reconstruct shards, useful for address verification and account management.

## Authentication

This endpoint requires authentication.

**Authentication Type**: Token Authentication  
**Required**: Valid user token  
**User Requirements**: User must be authenticated and have a valid account

## Request Body

```json
{
  "mnemonic": "abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon about"
}
```

**Request Fields:**
- `mnemonic` (string, required): The complete 12-word mnemonic phrase

### Field Constraints
- **Mnemonic**: Must be a valid 12-word mnemonic phrase
- **Format**: Space-separated words in the correct order
- **Validation**: Must be a valid mnemonic that can derive an address

## Response

### Success Response (200 OK)

```json
{
  "address": "5GrwvaEF5zXb26Fz9rcQpDWS57CtERHpNehXCPcNoHGKutQY"
}
```

**Response Fields:**
- `address` (string): The blockchain address derived from the mnemonic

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
  "error": "could not get address"
}
```

**Error Conditions:**
- Invalid mnemonic format
- Mnemonic cannot derive a valid address
- Fennel subservice is unavailable

## Example Usage

### Get Self-Custodial Account Address

```bash
curl -X POST "https://fennel.network/api/v1/onetrust/get_self_custodial_account_address/" \
  -H "Authorization: Token your_auth_token_here" \
  -H "Content-Type: application/json" \
  -d '{
    "mnemonic": "abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon about"
  }'
```

### Success Response Example

```json
{
  "address": "5GrwvaEF5zXb26Fz9rcQpDWS57CtERHpNehXCPcNoHGKutQY"
}
```

### Error Response Example

```json
{
  "error": "could not get address"
}
```

## Processing Flow

1. **Authentication Validation**: Verifies the provided authentication token
2. **User Identification**: Identifies the authenticated user
3. **Mnemonic Validation**: Validates the provided mnemonic format
4. **Subservice Call**: Calls Fennel subservice to derive address from mnemonic
5. **Address Derivation**: Derives the blockchain address from the mnemonic
6. **Response**: Returns the derived address

## Address Derivation Process

### Mnemonic Processing
- **Mnemonic Validation**: Validates the 12-word mnemonic format
- **Seed Generation**: Generates seed from the mnemonic phrase
- **Key Derivation**: Derives cryptographic keys from the seed
- **Address Generation**: Generates the blockchain address from the keys

### Cryptographic Operations
- **BIP39 Compliance**: Uses BIP39 standard for mnemonic processing
- **Key Derivation**: Uses standard key derivation functions
- **Address Format**: Generates addresses in the correct blockchain format

### Security Considerations
- **Mnemonic Handling**: Processes mnemonic securely
- **No Storage**: The mnemonic is not stored or logged
- **Secure Transmission**: Address is transmitted securely

## Use Cases

### Address Verification
- **Mnemonic Validation**: Verify that a mnemonic generates the expected address
- **Account Verification**: Confirm account ownership
- **Address Confirmation**: Confirm the correct address for operations

### Account Management
- **Address Retrieval**: Get the address for a known mnemonic
- **Account Setup**: Set up accounts with known mnemonics
- **Address Lookup**: Look up addresses for account management

### Integration Scenarios
- **External Integration**: Integrate with external systems using mnemonics
- **Wallet Integration**: Import accounts into external wallets
- **Development Testing**: Test address derivation in development

## Error Handling

### Common Error Scenarios

#### Invalid Mnemonic Format
```json
{
  "error": "could not get address"
}
```
**Resolution**: Ensure the mnemonic is a valid 12-word phrase

#### Subservice Unavailable
```json
{
  "error": "could not get address"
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
- **Service Endpoint**: `/get_address`
- **Request Format**: POST with mnemonic in data payload
- **Response Format**: JSON with address
- **Timeout**: [TIMEOUT_DURATION] for service calls

### Mnemonic Processing
- **Format Validation**: Validates mnemonic format before processing
- **Secure Handling**: Handles mnemonic securely without storage
- **Address Derivation**: Uses standard cryptographic derivation

### Response Format
- **Simple Response**: Returns only the address
- **Secure Transmission**: Address is transmitted securely
- **No Additional Data**: Only returns the requested address

## Security Considerations

### Authentication & Authorization
- **Token Authentication**: All requests must include valid authentication
- **User Validation**: Only authenticated users can derive addresses
- **Access Control**: Controls access to address derivation functionality

### Key Management
- **Mnemonic Security**: Mnemonic is handled securely without storage
- **No Logging**: Sensitive mnemonic data is not logged
- **Secure Processing**: Address derivation is performed securely

### Data Protection
- **No Storage**: The mnemonic is not stored anywhere
- **Secure Transmission**: Address is transmitted securely
- **Minimal Data**: Only returns the requested address

## Best Practices

### Mnemonic Handling
- **Secure Input**: Handle mnemonic input securely
- **Validation**: Validate mnemonic format before processing
- **No Storage**: Never store or log mnemonic data

### Security
- **Mnemonic Protection**: Protect mnemonic data during processing
- **Secure Transmission**: Use secure channels for all communication
- **Access Control**: Implement proper access control

### Error Handling
- **Mnemonic Validation**: Validate mnemonic format before processing
- **Service Availability**: Handle subservice unavailability gracefully
- **Authentication**: Implement proper authentication error handling

## Comparison with Other Endpoints

| **Aspect** | **Get Self-Custodial Account Address** | **Reconstruct Self-Custodial Account** | **Download Self-Custodial Account** |
|------------|--------------------------------------|---------------------------------------|-----------------------------------|
| **Purpose** | Get address from mnemonic | Reconstruct mnemonic from shards | Download complete account data |
| **Input** | Complete mnemonic | User shard | User shard |
| **Output** | Address only | Complete mnemonic | Complete account JSON |
| **Use Case** | Address verification | Account recovery | Account backup/migration |

## Notes

- This endpoint derives a blockchain address from a complete mnemonic phrase
- The mnemonic is not stored or logged anywhere in the system
- Uses the Fennel subservice for secure address derivation
- This endpoint is useful for address verification and account management
- The mnemonic must be a valid 12-word phrase in the correct format
- The endpoint provides a simple way to get an address from a known mnemonic
- This is useful for external integrations and wallet compatibility
- The address derivation follows standard cryptographic practices
- The endpoint is designed for address verification rather than account creation
- This endpoint complements the shard-based self-custodial account system
