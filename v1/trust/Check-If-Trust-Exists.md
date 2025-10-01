# Check If Trust Exists

```HTTP
GET /v1/trust/check_if_trust_exists/
```

Checks if a trust relationship exists between the authenticated user and another user. This endpoint allows users to verify trust relationships before performing trust-dependent operations.

## Authentication

This endpoint requires authentication. Include your token in the Authorization header:

```
Authorization: Token your_auth_token_here
```

## URL Parameters

- **address** (string, required): Blockchain address of the user to check trust relationship with

## Response

### Success Response (200 OK)

```json
{
  "trust_exists": true
}
```

```json
{
  "trust_exists": false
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
curl -X GET "https://fennel.network/api/v1/trust/check_if_trust_exists/?address=5GrwvaEF5zXb26Fz9rcQpDWS57CtERHpNehXCPcNoHGKutQY" \
  -H "Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b"
```

## Processing Flow

1. **Authentication**: Validates the authenticated user
2. **Address Validation**: Checks if the target address exists in the system
3. **Trust Check**: Queries TrustConnection records for trust relationship
4. **Response**: Returns boolean indicating trust existence

## Trust Verification

### Database Query
- Checks TrustConnection records in the database
- Looks for relationship between authenticated user and target user
- Returns boolean result based on record existence

### Trust Relationship
- Verifies if authenticated user trusts the target user
- Unidirectional trust verification (A trusts B)
- Does not check reverse trust relationship

## Error Conditions

### User Not Found
```json
{
  "detail": "Not found."
}
```
**Cause**: The specified blockchain address does not exist in the system

## Use Cases

### Trust Verification
- Verify trust relationships before operations
- Check if users are trusted before granting access
- Validate trust status for security purposes

### Access Control
- Use trust verification for access control decisions
- Implement trust-based permissions
- Build trust-dependent applications

### Trust Network Analysis
- Analyze trust relationships in the network
- Identify trusted users for operations
- Build trust-based user interfaces

## Trust Verification Workflow

### 1. Check Trust Existence
```bash
curl -X GET "https://fennel.network/api/v1/trust/check_if_trust_exists/?address=target_user_address" \
  -H "Authorization: Token your_token"
```

### 2. Issue Trust (if needed)
```bash
curl -X POST https://fennel.network/api/v1/trust/issue_trust/ \
  -H "Authorization: Token your_token" \
  -d '{"address": "target_user_address"}'
```

### 3. Perform Trust-Dependent Operation
```bash
# Use trust verification result for access control
if trust_exists:
    # Allow operation
else:
    # Deny operation or request trust
```

## Integration with Trust System

### Trust Connections
- Checks against TrustConnection records
- Verifies established trust relationships
- Part of overall trust verification system

### Trust Management
- Used before trust-dependent operations
- Enables trust-based access control
- Supports trust network applications

### Security Applications
- Trust verification for security decisions
- Access control based on trust relationships
- Trust-based permission systems

## Security Considerations

### Access Control
- Only verifies trust for the authenticated user
- Users cannot check other users' trust relationships
- Maintains privacy of trust verification

### Data Privacy
- Only returns boolean trust existence
- Does not expose detailed trust information
- Maintains appropriate information disclosure

## Trust Relationship Properties

### Unidirectional Trust
- Checks if authenticated user trusts target user
- Does not check reverse trust relationship
- Unidirectional trust verification

### Database Verification
- Checks against database records
- Real-time trust verification
- Immediate trust status response

### Trust Persistence
- Trust relationships persist until removed
- Verification reflects current trust status
- No caching of trust verification results

## Notes

- Returns boolean indicating trust existence
- Verifies unidirectional trust relationship
- Users cannot check other users' trust relationships
- Trust verification is real-time and database-based
- This endpoint provides trust verification for access control
- Trust existence is based on current database state
