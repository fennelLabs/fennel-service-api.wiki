# Accept Join Request

```HTTP
POST /v1/group/accept_join_request/
```

Approves a pending join request and adds the user to the API group. This endpoint allows group administrators to accept users who have requested to join their group.

## Authentication

This endpoint requires authentication. Include your token in the Authorization header:

```
Authorization: Token your_auth_token_here
```

## Prerequisites

- User must be an admin of the API group associated with the join request
- Join request must exist and be pending

## Request Body

```json
{
  "join_request_id": "integer"
}
```

### Parameters

- **join_request_id** (integer, required): ID of the join request to accept

## Response

### Success Response (200 OK)

```json
{
  "status": "Join request accepted successfully"
}
```

### Error Response (400 Bad Request)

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
curl -X POST https://fennel.network/api/v1/group/accept_join_request/ \
  -H "Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b" \
  -H "Content-Type: application/json" \
  -d '{
    "join_request_id": 123
  }'
```

## Processing Flow

1. **Request Lookup**: Finds the join request by ID
2. **Admin Check**: Verifies the authenticated user is an admin of the group
3. **User Addition**: Adds the requesting user to the group's user list
4. **Request Cleanup**: Deletes the join request record
5. **Response**: Returns success confirmation

## Join Request Process

### Request Acceptance
- User is added to the group's user list
- Join request record is deleted
- User gains immediate access to group resources

### Membership Benefits
- Access to group-specific API endpoints
- Participation in group operations
- Eligibility for group cryptographic operations

## Error Conditions

### Insufficient Privileges
```json
{
  "message": "You are not admin of this api group"
}
```
**Cause**: The authenticated user is not an administrator of the group associated with the join request

### Request Not Found
```json
{
  "detail": "Not found."
}
```
**Cause**: The specified join request ID does not exist

## Use Cases

### User Onboarding
- Approve new team members
- Add users to organizational groups
- Expand group membership

### Access Management
- Grant group access to approved users
- Control group membership through approval process
- Maintain group security and composition

### Administrative Functions
- Process membership applications
- Manage group growth and expansion
- Maintain appropriate group membership

## Integration with Request Management

### View Pending Requests
```bash
curl -X POST https://fennel.network/api/v1/group/get_join_requests/ \
  -H "Authorization: Token your_token" \
  -d '{"api_group_name": "your_group"}'
```

### Accept Specific Request
```bash
curl -X POST https://fennel.network/api/v1/group/accept_join_request/ \
  -H "Authorization: Token your_token" \
  -d '{"join_request_id": 123}'
```

## Security Considerations

### Access Control
- Only group admins can accept join requests
- Admin privileges are verified before acceptance
- Maintains group security and control

### Immediate Effect
- User addition is immediate and permanent
- No grace period or temporary access
- User gains full group membership rights

## Impact of Acceptance

### User Benefits
- Immediate access to group resources
- Can use group-specific API endpoints
- Eligible for group cryptographic operations
- Can participate in group communications

### Group Changes
- Group membership count increases
- User list is updated immediately
- Group capabilities may expand with new member

## Best Practices

### Request Review
- Review user information before acceptance
- Consider group capacity and needs
- Verify user credentials and purpose

### Documentation
- Keep track of accepted requests
- Document reasons for acceptance
- Maintain audit trails of membership changes

## Notes

- Only group administrators can accept join requests
- User addition is immediate and permanent
- Join request is automatically deleted upon acceptance
- Accepted users gain full group membership rights
- Use this endpoint to approve pending join requests
- Consider the impact on group composition and resources
- Accepted users can immediately use group features and resources
