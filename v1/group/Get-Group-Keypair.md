# Get Group Keypair

```HTTP
POST /v1/group/get_keypair/
```

Retrieves the Diffie-Hellman keypair for an API group. This endpoint allows group administrators to access the group's cryptographic keys for encryption and decryption operations.

## Authentication

This endpoint requires authentication. Include your token in the Authorization header:

```
Authorization: Token your_auth_token_here
```

## Prerequisites

- User must be an admin of the specified API group
- Group must have generated keypairs
- Group must exist and be active

## Request Body

```json
{
  "api_key": "string"
}
```

### Parameters

- **api_key** (string, required): API key of the group to retrieve keypair for

## Response

### Success Response (200 OK)

```json
{
  "public": "04a1b2c3d4e5f6789012345678901234567890abcdef1234567890abcdef123456",
  "secret": "1a2b3c4d5e6f789012345678901234567890abcdef1234567890abcdef123456"
}
```

### Error Response (400 Bad Request)

```json
{
  "error": "keypair not created"
}
```

## Example Usage

```bash
curl -X POST https://fennel.network/api/v1/group/get_keypair/ \
  -H "Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b" \
  -H "Content-Type: application/json" \
  -d '{
    "api_key": "a1b2c3d4e5f6789012345678901234567890abcdef1234567890abcdef123456"
  }'
```

## Processing Flow

1. **API Key Validation**: Validates the provided API key
2. **Group Lookup**: Finds the API group by API key
3. **Admin Check**: Verifies the authenticated user is a group admin
4. **Key Retrieval**: Retrieves public and private keys from group record
5. **Key Validation**: Checks if keys exist and are valid
6. **Response**: Returns the keypair or error if not found

## Key Information

### Public Key
- **Format**: Hexadecimal string (typically 66 characters)
- **Usage**: Used for encryption operations
- **Sharing**: Safe to share with other groups
- **Storage**: Stored in `public_diffie_hellman_key` field

### Private Key
- **Format**: Hexadecimal string (typically 64 characters)
- **Usage**: Used for decryption operations
- **Security**: Must be kept confidential
- **Storage**: Stored in `private_diffie_hellman_key` field

## Error Conditions

### Keypair Not Found
```json
{
  "error": "keypair not created"
}
```
**Cause**: The group has not generated keypairs yet or keys are missing

### Invalid API Key
**400 Bad Request**: The provided API key does not exist or is invalid

### Insufficient Privileges
**403 Forbidden**: The authenticated user is not a group admin

## Use Cases

### Encryption Operations
- Retrieve keys for group-to-group encryption
- Access keys for WhiteFlag message encryption
- Use keys for secure communication setup

### Key Management
- Verify that group keys exist
- Access keys for cryptographic operations
- Manage group encryption capabilities

### Integration Testing
- Retrieve keys for testing encryption functionality
- Verify key generation and storage
- Test group encryption workflows

## Security Considerations

### Access Control
- Only group administrators can retrieve keypairs
- API key validation ensures proper group access
- Admin privileges are verified before key retrieval

### Key Security
- Private keys are sensitive and should be protected
- Keys should be used immediately and not stored long-term
- Consider key rotation for enhanced security

## Integration with WhiteFlag

### Encrypted Messaging
- Group keypairs enable encrypted WhiteFlag messages
- Supports group-to-group secure communication
- Maintains WhiteFlag protocol standards

### Message Operations
- Public keys are used for message encryption
- Private keys are used for message decryption
- Enables secure group communications

## Key Usage Workflow

### 1. Generate Keys
```bash
curl -X POST https://fennel.network/api/v1/group/generate_keypair/ \
  -H "Authorization: Token your_token" \
  -d '{"api_key": "your_group_api_key"}'
```

### 2. Retrieve Keys
```bash
curl -X POST https://fennel.network/api/v1/group/get_keypair/ \
  -H "Authorization: Token your_token" \
  -d '{"api_key": "your_group_api_key"}'
```

### 3. Use for Encryption
- Use public key for encrypting messages to the group
- Use private key for decrypting messages from the group
- Share public key with other groups for secure communication

## Notes

- Only group administrators can retrieve keypairs
- Keys must be generated before they can be retrieved
- Private keys should be kept secure and confidential
- Public keys can be safely shared with other groups
- Keys enable encrypted WhiteFlag message operations
- Use keys immediately and avoid long-term storage
- Consider implementing key rotation for enhanced security
