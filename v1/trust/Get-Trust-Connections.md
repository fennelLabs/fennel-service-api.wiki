# Get Trust Connections

```HTTP
GET /v1/trust/get_trust_connections/
```

Retrieves all established trust connections for the authenticated user. This endpoint shows users that the authenticated user currently trusts, providing a view of their active trust relationships.

## Authentication

This endpoint requires authentication. Include your token in the Authorization header:

```
Authorization: Token your_auth_token_here
```

## Request Body

This endpoint does not require a request body.

## Response

### Success Response (200 OK)

```json
[
  {
    "id": 1,
    "timestamp": "2025-09-25T14:30:00Z",
    "trusted_user": {
      "id": 5,
      "username": "alice_user"
    }
  },
  {
    "id": 2,
    "timestamp": "2025-09-25T15:45:00Z",
    "trusted_user": {
      "id": 6,
      "username": "bob_user"
    }
  },
  {
    "id": 3,
    "timestamp": "2025-09-26T09:20:00Z",
    "trusted_user": {
      "id": 7,
      "username": "charlie_user"
    }
  }
]
```

## Example Usage

```bash
curl -X GET https://fennel.network/api/v1/trust/get_trust_connections/ \
  -H "Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b"
```

## Processing Flow

1. **Authentication**: Validates the authenticated user
2. **Connection Retrieval**: Fetches all TrustConnection records where the authenticated user is the trusting user
3. **Data Formatting**: Formats connection data with trusted user information
4. **Response**: Returns list of established trust connections

## Response Structure

Each trust connection in the response contains:

### Connection Information
- **id** (integer): Unique identifier for the trust connection
- **timestamp** (string): When the trust relationship was established

### Trusted User Information
- **trusted_user** (object): Details about the user who is trusted
  - **id** (integer): User's unique identifier
  - **username** (string): User's username

## Use Cases

### Trust Network Overview
- View all users that you currently trust
- Understand your trust network composition
- Monitor trust relationship history

### Trust Management
- Review established trust relationships
- Identify users for potential trust removal
- Manage trust network connections

### Network Analysis
- Analyze trust network patterns
- Identify highly trusted users
- Build trust-based applications

## Trust Connection Management

### View Trust Connections
```bash
curl -X GET https://fennel.network/api/v1/trust/get_trust_connections/ \
  -H "Authorization: Token your_token"
```

### Remove Trust Connection
```bash
curl -X POST https://fennel.network/api/v1/trust/remove_trust/ \
  -H "Authorization: Token your_token" \
  -d '{"address": "trusted_user_address"}'
```

### Check Trust Existence
```bash
curl -X GET https://fennel.network/api/v1/trust/check_if_trust_exists/ \
  -H "Authorization: Token your_token" \
  -d '{"address": "user_address"}'
```

## Integration with Trust System

### Trust Connections
- Shows established trust relationships where user is the trusting party
- Connections are created via `/v1/trust/issue_trust/`
- Connections can be removed via `/v1/trust/remove_trust/`

### Trust Verification
- Trust connections can be verified on the blockchain
- Public verification of trust relationships
- Immutable trust history

### Trust Network
- Part of the overall trust network
- Contributes to user reputation and credibility
- Enables trust-based applications and services

## Security Considerations

### Access Control
- Only shows connections for the authenticated user
- Users cannot view other users' trust connections
- Maintains privacy of trust relationship data

### Data Privacy
- Only shows basic user information (id, username)
- Does not expose sensitive user data
- Maintains appropriate information disclosure

## Trust Connection Properties

### Unidirectional Trust
- Trust connections are unidirectional (A trusts B ≠ B trusts A)
- Shows only users that the authenticated user trusts
- Does not show users who trust the authenticated user

### Blockchain Verification
- All trust connections are recorded on the blockchain
- Public verification of trust relationships
- Immutable trust history

### Trust Persistence
- Trust connections persist until explicitly removed
- Trust relationships remain active indefinitely
- No automatic expiration of trust connections

## Notes

- Returns only outgoing trust connections (users that you trust)
- Does not show incoming trust connections (users who trust you)
- Trust connections are unidirectional relationships
- All trust connections are publicly verifiable on the blockchain
- Trust connections can be removed but history remains
- This endpoint provides read-only access to trust connection data
