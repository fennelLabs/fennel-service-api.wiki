# Get Group Users

```HTTP
POST /v1/group/get_api_group_users/
```

Retrieves detailed information about all users in an API group, including their cryptographic keys and blockchain information. This endpoint provides comprehensive user data for group management and operations.

## Authentication

This endpoint requires authentication. Include your token in the Authorization header:

```
Authorization: Token your_auth_token_here
```

## Prerequisites

- User must be a member of the specified API group
- Group must exist and be active

## Request Body

```json
{
  "api_group_name": "string"
}
```

### Parameters

- **api_group_name** (string, required): Name of the API group to retrieve users for

## Response

### Success Response (200 OK)

```json
[
  {
    "username": "admin_user",
    "mnemonic": "abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon about",
    "public_key": "04a1b2c3d4e5f6789012345678901234567890abcdef1234567890abcdef123456"
  },
  {
    "username": "member1",
    "mnemonic": "abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon about",
    "public_key": "04b2c3d4e5f6789012345678901234567890abcdef1234567890abcdef123456"
  },
  {
    "username": "member2",
    "mnemonic": "abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon abandon about",
    "public_key": "04c3d4e5f6789012345678901234567890abcdef1234567890abcdef123456"
  }
]
```

### Error Response (400 Bad Request)

```json
{
  "message": "You are not a member of this api group"
}
```

### Error Response (404 Not Found)

```json
{
  "detail": "Not found."
}
```

## Example Usage

```bash
curl -X POST https://fennel.network/api/v1/group/get_api_group_users/ \
  -H "Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b" \
  -H "Content-Type: application/json" \
  -d '{
    "api_group_name": "humanitarian_org"
  }'
```

## Processing Flow

1. **Group Lookup**: Finds the API group by name
2. **Membership Check**: Verifies the authenticated user is a group member
3. **User Retrieval**: Retrieves all users in the group
4. **Key Information**: Fetches cryptographic keys for each user
5. **Response**: Returns comprehensive user information

## Response Structure

Each user in the response contains:

### User Information
- **username** (string): User's username
- **mnemonic** (string): User's blockchain mnemonic seed phrase
- **public_key** (string): User's Diffie-Hellman public key

### Cryptographic Data
- **mnemonic**: 12-word seed phrase for blockchain account
- **public_key**: ECDH public key for encryption operations

## Use Cases

### Group Management
- View all group members and their information
- Monitor group composition and membership
- Manage group user accounts

### Cryptographic Operations
- Access user public keys for encryption
- Coordinate group encryption operations
- Set up secure communication channels

### Administrative Functions
- Audit group membership
- Verify user account information
- Monitor group cryptographic capabilities

## Security Considerations

### Sensitive Information
- **Mnemonic phrases**: Highly sensitive, provide access to blockchain accounts
- **Public keys**: Safe to share, used for encryption
- **Usernames**: Public information

### Access Control
- Only group members can view group user information
- Non-members cannot access group user data
- Membership is verified before data access

## Data Privacy

### Mnemonic Exposure
- Mnemonic phrases are sensitive and provide full account access
- Should be handled with extreme care
- Consider the security implications of exposing mnemonics

### Public Key Sharing
- Public keys are safe to share
- Used for encryption operations
- Can be shared with other groups for secure communication

## Integration Notes

### Blockchain Operations
- Mnemonic phrases enable blockchain account access
- Users can use mnemonics for blockchain operations
- Public keys enable encrypted communications

### Group Encryption
- Public keys are used for group encryption operations
- Enable secure group-to-group communication
- Support WhiteFlag encrypted messaging

## Best Practices

### Data Handling
- Treat mnemonic phrases as highly sensitive
- Use public keys for encryption operations
- Implement proper access controls

### Security Measures
- Limit access to this endpoint
- Monitor usage of sensitive information
- Consider implementing audit logging

## Notes

- Only group members can access group user information
- Mnemonic phrases provide full blockchain account access
- Public keys are safe to share and use for encryption
- This endpoint exposes sensitive cryptographic information
- Use with caution and implement proper security measures
- Consider the implications of exposing mnemonic phrases
- Public keys can be used for group encryption operations
