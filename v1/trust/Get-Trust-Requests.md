# Get Trust Requests

```HTTP
GET /v1/trust/get_trust_requests/
```

Retrieves all incoming trust requests for the authenticated user. This endpoint allows users to view trust requests that other users have sent to them, enabling them to review and potentially accept these requests.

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
    "timestamp": "2025-09-26T10:30:00Z",
    "requesting_user": {
      "id": 5,
      "username": "alice_user"
    }
  },
  {
    "id": 2,
    "timestamp": "2025-09-26T11:15:00Z",
    "requesting_user": {
      "id": 6,
      "username": "bob_user"
    }
  },
  {
    "id": 3,
    "timestamp": "2025-09-26T12:00:00Z",
    "requesting_user": {
      "id": 7,
      "username": "charlie_user"
    }
  }
]
```

## Example Usage

```bash
curl -X GET https://fennel.network/api/v1/trust/get_trust_requests/ \
  -H "Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b"
```

## Processing Flow

1. **Authentication**: Validates the authenticated user
2. **Request Retrieval**: Fetches all TrustRequest records where the authenticated user is the target
3. **Data Formatting**: Formats request data with user information
4. **Response**: Returns list of incoming trust requests

## Response Structure

Each trust request in the response contains:

### Request Information
- **id** (integer): Unique identifier for the trust request
- **timestamp** (string): When the trust request was created

### Requesting User Information
- **requesting_user** (object): Details about the user who sent the request
  - **id** (integer): User's unique identifier
  - **username** (string): User's username

## Use Cases

### Trust Request Management
- View all incoming trust requests
- Review users who want to establish trust relationships
- Make informed decisions about trust requests

### Trust Network Building
- Identify potential trust connections
- Build trust network through request acceptance
- Establish trust relationships with interested users

### User Verification
- Review requesting users before accepting trust
- Verify user identities and purposes
- Maintain trust network quality

## Trust Request Workflow

### 1. View Incoming Requests
```bash
curl -X GET https://fennel.network/api/v1/trust/get_trust_requests/ \
  -H "Authorization: Token your_token"
```

### 2. Accept Trust Request (Issue Trust)
```bash
curl -X POST https://fennel.network/api/v1/trust/issue_trust/ \
  -H "Authorization: Token your_token" \
  -d '{"address": "requesting_user_address"}'
```

### 3. View Trust Connections
```bash
curl -X GET https://fennel.network/api/v1/trust/get_trust_connections/ \
  -H "Authorization: Token your_token"
```

## Integration with Trust System

### Trust Requests
- Shows requests where authenticated user is the target
- Requests are sent by other users via `/v1/trust/request_trust/`
- Requests can be cancelled by the requesting user

### Trust Establishment
- Users can accept requests by issuing trust
- Trust requests do not automatically establish trust
- Explicit trust issuance is required

### Request Management
- Requests remain until accepted or cancelled
- Users can ignore requests without action
- Request history is maintained

## Security Considerations

### Access Control
- Only shows requests for the authenticated user
- Users cannot view other users' trust requests
- Maintains privacy of trust request data

### Data Privacy
- Only shows basic user information (id, username)
- Does not expose sensitive user data
- Maintains appropriate information disclosure

## Trust Request Status

### Pending Requests
- Requests appear in this list until action is taken
- Requests remain until accepted or cancelled
- No automatic expiration of requests

### Request Actions
- **Accept**: Issue trust to the requesting user
- **Ignore**: Leave request pending (no action required)
- **Cancel**: Requesting user can cancel their own request

## Notes

- Returns only incoming trust requests (where user is the target)
- Does not show outgoing trust requests (sent by the user)
- Trust requests do not automatically establish trust relationships
- Users must explicitly issue trust to accept requests
- Requests remain in the list until accepted or cancelled
- This endpoint provides read-only access to trust request data
