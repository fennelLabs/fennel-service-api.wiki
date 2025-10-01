# Get Group List

```HTTP
GET /v1/group/get_list/
```

Retrieves a list of all available API groups in the system. This endpoint provides public information about groups, including their names and public cryptographic keys.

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
    "name": "humanitarian_org",
    "public_diffie_hellman_key": "04a1b2c3d4e5f6789012345678901234567890abcdef1234567890abcdef123456"
  },
  {
    "id": 2,
    "name": "emergency_services",
    "public_diffie_hellman_key": "04b2c3d4e5f6789012345678901234567890abcdef1234567890abcdef123456"
  },
  {
    "id": 3,
    "name": "research_institute",
    "public_diffie_hellman_key": null
  }
]
```

## Example Usage

```bash
curl -X GET https://fennel.network/api/v1/group/get_list/ \
  -H "Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b"
```

## Response Structure

Each group in the response contains:

### Group Information
- **id** (integer): Unique identifier for the group
- **name** (string): Group name
- **public_diffie_hellman_key** (string|null): Public encryption key for the group

### Public Information Only
This endpoint returns only public information about groups:
- Group names are visible to all authenticated users
- Public cryptographic keys are included for encryption purposes
- Private information (API keys, secrets, member lists) is not exposed

## Use Cases

### Group Discovery
- Find available groups to join
- Discover groups for collaboration
- Browse public group information

### Encryption Setup
- Retrieve public keys for group-to-group encryption
- Set up encrypted communication channels
- Establish cryptographic relationships

### Integration Planning
- Identify potential collaboration partners
- Plan group-based integrations
- Research available group services

## Key Information

### Public Keys
- **Present**: Group has generated cryptographic keypairs
- **Null**: Group has not yet generated keypairs
- **Usage**: Used for establishing encrypted communication

### Group Visibility
- All active groups are visible
- Inactive groups are excluded from results
- No filtering or search capabilities

## Security Considerations

### Public Information
- Only non-sensitive information is exposed
- API keys and secrets are never included
- Member lists and admin information are private

### Access Control
- Requires authentication to view group list
- No additional permissions required
- All authenticated users can see all groups

## Integration Notes

### WhiteFlag Protocol
- Public keys can be used for WhiteFlag message encryption
- Enables group-to-group secure communication
- Supports encrypted message exchange

### Group Selection
- Use group names to identify target groups
- Check for public key availability before encryption
- Consider group purpose and membership requirements

## Notes

- Returns all active groups in the system
- Groups without generated keypairs show `null` for public key
- Results are ordered by group ID (creation order)
- No pagination or filtering options available
- Public keys are safe to share and use for encryption
- Group names should be used for identification in other endpoints
