# Get Join Requests

```HTTP
POST /v1/group/get_join_requests/
```

Retrieves all pending join requests for an API group. This endpoint allows group administrators to view and manage requests from users who want to join their group.

## Authentication

This endpoint requires authentication. Include your token in the Authorization header:

```
Authorization: Token your_auth_token_here
```

## Prerequisites

- User must be a member of the specified API group
- User must be an admin of the specified API group

## Request Body

```json
{
  "api_group_name": "string"
}
```

### Parameters

- **api_group_name** (string, required): Name of the API group to retrieve join requests for

## Response

### Success Response (200 OK)

```json
[
  {
    "id": 1,
    "user": {
      "id": 5,
      "username": "newuser1",
      "email": "newuser1@example.com"
    },
    "api_group": {
      "id": 1,
      "name": "humanitarian_org",
      "email": "admin@humanitarian.org",
      "active": true,
      "api_key": "a1b2c3d4e5f6789012345678901234567890abcdef1234567890abcdef123456",
      "api_secret": "f1e2d3c4b5a6978012345678901234567890abcdef1234567890abcdef123456",
      "request_counter": 150,
      "public_diffie_hellman_key": "04a1b2c3d4e5f6789012345678901234567890abcdef1234567890abcdef123456",
      "private_diffie_hellman_key": "1a2b3c4d5e6f789012345678901234567890abcdef1234567890abcdef123456"
    },
    "timestamp": "2025-09-26T10:30:00Z",
    "accepted": false,
    "rejected": false
  },
  {
    "id": 2,
    "user": {
      "id": 6,
      "username": "newuser2",
      "email": "newuser2@example.com"
    },
    "api_group": {
      "id": 1,
      "name": "humanitarian_org",
      "email": "admin@humanitarian.org",
      "active": true,
      "api_key": "a1b2c3d4e5f6789012345678901234567890abcdef1234567890abcdef123456",
      "api_secret": "f1e2d3c4b5a6978012345678901234567890abcdef1234567890abcdef123456",
      "request_counter": 150,
      "public_diffie_hellman_key": "04a1b2c3d4e5f6789012345678901234567890abcdef1234567890abcdef123456",
      "private_diffie_hellman_key": "1a2b3c4d5e6f789012345678901234567890abcdef1234567890abcdef123456"
    },
    "timestamp": "2025-09-26T11:15:00Z",
    "accepted": false,
    "rejected": false
  }
]
```

### Error Response (400 Bad Request)

```json
{
  "message": "You are not a member of this api group"
}
```

```json
{
  "message": "You are not admin of this api group"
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
curl -X POST https://fennel.network/api/v1/group/get_join_requests/ \
  -H "Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b" \
  -H "Content-Type: application/json" \
  -d '{
    "api_group_name": "humanitarian_org"
  }'
```

## Processing Flow

1. **Group Lookup**: Finds the API group by name
2. **Membership Check**: Verifies the user is a group member
3. **Admin Check**: Confirms the user is a group admin
4. **Request Retrieval**: Fetches all pending join requests for the group
5. **Response**: Returns detailed request information

## Response Structure

Each join request in the response contains:

### Request Information
- **id** (integer): Unique identifier for the join request
- **timestamp** (string): When the request was created
- **accepted** (boolean): Whether the request has been accepted
- **rejected** (boolean): Whether the request has been rejected

### User Information
- **user** (object): Details about the user requesting to join
  - **id** (integer): User's unique identifier
  - **username** (string): User's username
  - **email** (string): User's email address

### Group Information
- **api_group** (object): Complete group information
  - **id** (integer): Group's unique identifier
  - **name** (string): Group name
  - **email** (string): Group contact email
  - **active** (boolean): Group status
  - **api_key** (string): Group's API key
  - **api_secret** (string): Group's API secret
  - **request_counter** (integer): Group's request count
  - **public_diffie_hellman_key** (string): Group's public key
  - **private_diffie_hellman_key** (string): Group's private key

## Permission Requirements

### Group Membership
- User must be a member of the specified group
- Non-members cannot view join requests

### Admin Privileges
- User must be an admin of the specified group
- Only admins can view and manage join requests

## Use Cases

### Request Management
- View all pending join requests
- Review user information before approval
- Manage group membership requests

### Administrative Functions
- Monitor group membership requests
- Review potential new members
- Maintain group access control

### User Onboarding
- Process new member applications
- Review user credentials and information
- Make informed membership decisions

## Request Status

### Pending Requests
- **accepted**: false
- **rejected**: false
- Ready for admin review and decision

### Processed Requests
- **accepted**: true (request approved)
- **rejected**: true (request denied)
- Automatically removed from pending list

## Integration with Approval Process

### View Requests
```bash
curl -X POST https://fennel.network/api/v1/group/get_join_requests/ \
  -H "Authorization: Token your_token" \
  -d '{"api_group_name": "your_group"}'
```

### Accept Request
```bash
curl -X POST https://fennel.network/api/v1/group/accept_join_request/ \
  -H "Authorization: Token your_token" \
  -d '{"join_request_id": 123}'
```

## Security Considerations

### Access Control
- Only group admins can view join requests
- Sensitive group information is included in response
- Admin privileges are strictly enforced

### Data Privacy
- User information is exposed to group admins
- Group credentials are included in response
- Handle sensitive information appropriately

## Notes

- Only group administrators can view join requests
- Returns all pending requests for the specified group
- Includes complete user and group information
- Use request IDs to approve or reject specific requests
- Pending requests are automatically removed upon approval
- This endpoint provides comprehensive request management capabilities
