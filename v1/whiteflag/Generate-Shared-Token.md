# WhiteFlag Generate Shared Token

```HTTP
GET /v1/whiteflag/generate_shared_token/
```

Generates a random UUID token for use in shared cryptographic operations. This token can be used as a basis for creating public verification tokens or as a shared secret for authentication purposes.

## Authentication

This endpoint does not require authentication.

## Request Body

This endpoint does not require a request body.

## Response

### Success Response (200 OK)

```json
{
  "sharedToken": "9d991c6d-d792-46d3-a4a8-613617af2491"
}
```

## Example Usage

```bash
curl -X GET https://fennel.network/api/v1/whiteflag/generate_shared_token/
```

## Use Cases

### Cryptographic Operations
- Base token for generating public verification hashes
- Shared secret for authentication between parties
- Nonce for preventing replay attacks

### Token-Based Authentication
- Generate tokens for Method 4 authentication (shared secret)
- Create unique identifiers for communication sessions
- Establish temporary authentication credentials

### Multi-Party Coordination
- Synchronize operations between multiple parties
- Create shared references for batch operations
- Establish common identifiers for group communications

## Token Properties

- **Format**: UUID version 4 (random)
- **Length**: 36 characters including hyphens
- **Uniqueness**: Cryptographically random generation
- **Validity**: No expiration (application-dependent)

## Security Considerations

- Tokens are generated using cryptographically secure random number generation
- Each request generates a completely new, unique token
- Tokens should be transmitted securely when used as shared secrets
- Consider token lifetime and rotation policies for security

## Integration Examples

### Generate and Use for Public Token
```bash
# Step 1: Generate shared token
SHARED_TOKEN=$(curl -s -X GET https://fennel.network/api/v1/whiteflag/generate_shared_token/ | jq -r '.sharedToken')

# Step 2: Use in public token generation
curl -X POST https://fennel.network/api/v1/whiteflag/generate_public_token/ \
  -H "Content-Type: application/json" \
  -d "{\"sharedToken\":\"$SHARED_TOKEN\",\"address\":\"your_address\"}"
```

### Use for Authentication
```bash
# Generate token for shared secret authentication
TOKEN=$(curl -s -X GET https://fennel.network/api/v1/whiteflag/generate_shared_token/ | jq -r '.sharedToken')

# Use in authentication message
curl -X POST https://fennel.network/api/v1/whiteflag/authenticate/ \
  -H "Content-Type: application/json" \
  -d "{\"verificationMethod\":\"4\",\"verificationData\":\"$TOKEN\"}"
```

## Notes

- Each request generates a fresh, unique token
- Tokens follow UUID v4 format with standard hyphen placement
- No server-side storage of generated tokens
- Suitable for one-time use or session-based operations
- Can be used immediately after generation
- No rate limiting applied to token generation
- Tokens are suitable for both public and private cryptographic operations
