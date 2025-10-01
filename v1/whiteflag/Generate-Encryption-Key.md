# Generate Encryption Key

```HTTP
POST /v1/whiteflag/generate_encryption_key/<int:group_id>/
```

Generates a shared encryption key between the authenticated user's API group and a target API group using Diffie-Hellman key exchange. This enables secure group-to-group encrypted communication using WhiteFlag protocol standards.

## Authentication

This endpoint requires authentication.

**Authentication Type**: Token Authentication  
**Required**: Valid user token  
**User Requirements**: User must be a member of an API group

## URL Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `group_id` | integer | Yes | The ID of the target API group to generate a shared key with |

## Request Body

This endpoint does not require a request body.

## Response

### Success Response (200 OK)

```json
{
    "success": true,
    "shared_secret": "generated_shared_secret_key"
}
```

**Response Fields:**
- `success` (boolean): Indicates if the shared secret was generated successfully
- `shared_secret` (string): The generated shared encryption key for group-to-group communication

### Error Response (400 Bad Request)

```json
{
    "error": "group_id is required"
}
```

**Error Conditions:**
- Missing or invalid `group_id` parameter
- User is not a member of any API group
- Target API group does not exist

### Error Response (500 Internal Server Error)

```json
{
    "success": false,
    "error": "our API group has no keypair"
}
```

**Error Conditions:**
- Source API group lacks Diffie-Hellman keypair
- Target API group lacks Diffie-Hellman keypair
- Fennel CLI service is unreachable
- Key generation failed

## Example Usage

### Generate Shared Key with Group ID 5

```bash
curl -X POST https://fennel.network/api/v1/whiteflag/generate_encryption_key/5/ \
  -H "Authorization: Token your_auth_token_here" \
  -H "Content-Type: application/json"
```

### Success Response Example

```json
{
    "success": true,
    "shared_secret": "a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6q7r8s9t0u1v2w3x4y5z6"
}
```

### Error Response Example

```json
{
    "success": false,
    "error": "shared secret not generated"
}
```

## Processing Flow

1. **Parameter Validation**: Validates that `group_id` is provided
2. **User Group Retrieval**: Gets the authenticated user's API group
3. **Target Group Lookup**: Retrieves the target API group by ID
4. **Keypair Verification**: Checks if both groups have Diffie-Hellman keypairs
5. **Automatic Key Generation**: Generates keypairs for groups that don't have them
6. **Shared Secret Generation**: Uses Fennel CLI service to perform ECDH key exchange
7. **Response**: Returns the shared secret or error details

## Key Generation Process

### Automatic Keypair Generation
If either API group lacks a Diffie-Hellman keypair, the system automatically generates one:

1. **Key Generation**: Creates new ECDH keypair using Fennel CLI service
2. **Database Storage**: Stores public and private keys in the API group record
3. **Validation**: Ensures keypair generation was successful before proceeding

### Diffie-Hellman Key Exchange
The shared secret generation uses Elliptic Curve Diffie-Hellman (ECDH):

1. **Private Key**: Uses the source group's private key
2. **Public Key**: Uses the target group's public key
3. **ECDH Computation**: Performs key exchange via Fennel CLI service
4. **Shared Secret**: Returns the computed shared encryption key

## Dependencies

### Fennel CLI Service
- **Endpoint**: `{FENNEL_CLI_IP}/v1/accept_encryption_channel`
- **Method**: POST
- **Timeout**: 5 seconds
- **Purpose**: Performs the actual ECDH key exchange computation

### Database Requirements
- **API Groups**: Both source and target groups must exist
- **User Membership**: Authenticated user must be in an API group
- **Key Storage**: Groups must have or be able to generate Diffie-Hellman keypairs

## Use Cases

### Group-to-Group Encryption
- Enable encrypted communication between different API groups
- Establish secure channels for inter-group messaging
- Create shared encryption contexts for collaborative operations

### WhiteFlag Protocol Integration
- Generate keys for WhiteFlag message encryption between groups
- Establish cryptographic relationships for protocol compliance
- Enable secure group-to-group signal transmission

### Multi-Group Applications
- Secure communication in multi-tenant applications
- Encrypted data sharing between organizational groups
- Cross-group collaboration with privacy guarantees

## Security Considerations

### Key Management
- **Automatic Generation**: Keypairs are generated automatically if missing
- **Secure Storage**: Private keys are stored securely in the database
- **Key Exchange**: Uses industry-standard ECDH for key exchange
- **Shared Secrets**: Generated keys are suitable for symmetric encryption

### Access Control
- **Authentication Required**: Only authenticated users can generate keys
- **Group Membership**: Users must be members of API groups
- **Group Validation**: Target groups must exist and be accessible

### Cryptographic Security
- **ECDH Standard**: Uses elliptic curve Diffie-Hellman for key exchange
- **Forward Secrecy**: Each key exchange generates a unique shared secret
- **Key Isolation**: Keys are specific to the two groups involved

## Error Handling

### Common Error Scenarios

#### Missing Group ID
```json
{
    "error": "group_id is required"
}
```
**Resolution**: Ensure the URL includes a valid group ID parameter

#### Group Not Found
```json
{
    "success": false,
    "error": "their API group has no keypair"
}
```
**Resolution**: Verify the target group exists and has proper keypair configuration

#### Service Unavailable
```json
{
    "success": false,
    "error": "shared secret not generated"
}
```
**Resolution**: Check Fennel CLI service availability and network connectivity

## Integration Notes

### WhiteFlag Protocol
This endpoint is designed to work with WhiteFlag protocol standards:
- **Group Encryption**: Enables group-to-group encrypted messaging
- **Key Exchange**: Follows WhiteFlag key exchange patterns
- **Protocol Compliance**: Maintains compatibility with WhiteFlag specifications

### API Group Management
Integrates with the API Group Management system:
- **Group Membership**: Requires users to be in API groups
- **Key Management**: Automatically manages group keypairs
- **Cross-Group Operations**: Enables secure inter-group communication

### Fennel CLI Integration
Relies on the Fennel CLI service for cryptographic operations:
- **Key Generation**: Uses CLI for ECDH keypair generation
- **Key Exchange**: Performs actual cryptographic computations
- **Service Dependency**: Requires Fennel CLI service to be operational

## Best Practices

### Key Generation
- **Pre-Generate Keys**: Consider generating keypairs for groups in advance
- **Monitor Service Health**: Ensure Fennel CLI service is available
- **Error Handling**: Implement proper error handling for key generation failures

### Security
- **Secure Storage**: Ensure shared secrets are stored securely after generation
- **Key Rotation**: Consider implementing key rotation policies
- **Access Control**: Verify group membership before key generation

### Performance
- **Caching**: Consider caching shared secrets for frequently communicating groups
- **Timeout Handling**: Implement appropriate timeouts for CLI service calls
- **Error Recovery**: Handle temporary service unavailability gracefully

## Notes

- This endpoint enables secure group-to-group communication using WhiteFlag standards
- Shared secrets are generated using industry-standard ECDH key exchange
- Keypairs are automatically generated for groups that don't have them
- The endpoint requires both groups to exist and be properly configured
- Generated shared secrets can be used for symmetric encryption between groups
- Integration with Fennel CLI service is required for cryptographic operations
- This is a critical endpoint for multi-group WhiteFlag applications
