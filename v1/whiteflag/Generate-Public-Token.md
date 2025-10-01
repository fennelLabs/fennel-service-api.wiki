# WhiteFlag Generate Public Token

```HTTP
POST /v1/whiteflag/generate_public_token/
```

Generates a public verification token by hashing a shared token with a blockchain address. This creates a cryptographic hash that can be used for public verification while keeping the original shared token secret.

## Authentication

This endpoint does not require authentication.

## Request Body

```json
{
  "sharedToken": "string",
  "address": "string"
}
```

### Parameters

- **sharedToken** (string, required): UUID token (typically from `/generate_shared_token/`)
- **address** (string, required): Blockchain address to include in the hash

## Response

### Success Response (200 OK)

```
"a1b2c3d4e5f67890123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef0123456789abcdef"
```

The response is a 128-character hexadecimal string (SHA3-512 hash).

## Example Usage

```bash
# Generate public token with shared token and address
curl -X POST https://fennel.network/api/v1/whiteflag/generate_public_token/ \
  -H "Content-Type: application/json" \
  -d '{
    "sharedToken": "9d991c6d-d792-46d3-a4a8-613617af2491",
    "address": "5GrwvaEF5zXb26Fz9rcQpDWS57CtERHpNehXCPcNoHGKutQY"
  }'
```

## Complete Workflow Example

```bash
# Step 1: Generate shared token
SHARED_TOKEN=$(curl -s -X GET https://fennel.network/api/v1/whiteflag/generate_shared_token/ | jq -r '.sharedToken')
echo "Shared Token: $SHARED_TOKEN"

# Step 2: Generate public token
PUBLIC_TOKEN=$(curl -s -X POST https://fennel.network/api/v1/whiteflag/generate_public_token/ \
  -H "Content-Type: application/json" \
  -d "{\"sharedToken\":\"$SHARED_TOKEN\",\"address\":\"5GrwvaEF5zXb26Fz9rcQpDWS57CtERHpNehXCPcNoHGKutQY\"}")
echo "Public Token: $PUBLIC_TOKEN"

# Step 3: Use public token for verification
curl -X POST https://fennel.network/api/v1/whiteflag/authenticate/ \
  -H "Content-Type: application/json" \
  -d "{\"verificationMethod\":\"4\",\"verificationData\":\"$PUBLIC_TOKEN\"}"
```

## Cryptographic Details

### Hash Algorithm
- **Algorithm**: SHA3-512
- **Input**: JSON string `{"sharedToken":"uuid","address":"blockchain_address"}`
- **Output**: 512-bit hash as 128-character hexadecimal string

### Hash Input Format
```json
{"sharedToken":"9d991c6d-d792-46d3-a4a8-613617af2491","address":"5GrwvaEF5zXb26Fz9rcQpDWS57CtERHpNehXCPcNoHGKutQY"}
```

## Use Cases

### Public Verification
- Create publicly shareable verification tokens
- Enable third-party verification without revealing shared secrets
- Establish proof of address ownership combined with shared knowledge

### Authentication Chains
- Link blockchain addresses to authentication credentials
- Create verifiable authentication without exposing private keys
- Enable cross-platform identity verification

### Multi-Factor Authentication
- Combine "something you know" (shared token) with "something you have" (address)
- Create composite authentication factors
- Enable secure authentication across multiple systems

## Security Properties

- **One-way**: Cannot derive shared token or address from public token
- **Deterministic**: Same inputs always produce same output
- **Collision-resistant**: SHA3-512 provides strong collision resistance
- **Address-binding**: Links the token to a specific blockchain address

## Notes

- The public token is safe to share publicly or store in databases
- Same shared token + address combination always produces the same public token
- Different addresses with the same shared token produce completely different public tokens
- The shared token should remain secret between communicating parties
- Public tokens can be used for verification without revealing the original shared token
- Suitable for creating verifiable credentials tied to blockchain addresses
