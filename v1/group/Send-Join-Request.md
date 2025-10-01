# Send Join Request

```HTTP
POST /v1/group/send_join_request/
```

Sends a request to join an API group. This endpoint allows users to request membership in a group, which must be approved by group administrators.

## Authentication

This endpoint requires authentication. Include your token in the Authorization header:

```
Authorization: Token your_auth_token_here
```

## Request Body

```json
{
  "api_group_name": "string"
}
```

### Parameters

- **api_group_name** (string, required): Name of the API group to request to join

## Response

### Success Response (200 OK)

```json
{
  "status": "Join request sent successfully"
}
```

### Error Response (400 Bad Request)

```json
{
  "message": "You are already a member of this api group"
}
```

```json
{
  "message": "You have already sent a join request"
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
curl -X POST https://fennel.network/api/v1/group/send_join_request/ \
  -H "Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b" \
  -H "Content-Type: application/json" \
  -d '{
    "api_group_name": "humanitarian_org"
  }'
```

## Processing Flow

1. **Group Lookup**: Finds the API group by name
2. **Membership Check**: Verifies the user is not already a member
3. **Request Check**: Confirms no pending join request exists
4. **Request Creation**: Creates a new join request record
5. **Response**: Returns success confirmation

## Join Request Process

### Request Creation
- Creates `APIGroupJoinRequest` record
- Associates request with user and group
- Sets timestamp for request tracking
- Initializes status as pending

### Request Status
- **Pending**: Request is awaiting admin approval
- **Accepted**: Request has been approved
- **Rejected**: Request has been denied

## Error Conditions

### Already a Member
```json
{
  "message": "You are already a member of this api group"
}
```
**Cause**: The user is already a member of the specified group

### Duplicate Request
```json
{
  "message": "You have already sent a join request"
}
```
**Cause**: The user has already sent a pending join request to this group

### Group Not Found
```json
{
  "detail": "Not found."
}
```
**Cause**: The specified group name does not exist

## Use Cases

### Group Membership
- Request to join organizations or teams
- Apply for access to group resources
- Seek collaboration opportunities

### Access Control
- Controlled group membership through approval process
- Prevent unauthorized group access
- Maintain group security and composition

### User Onboarding
- Formal process for joining groups
- Admin oversight of new members
- Structured membership management

## Approval Process

### Admin Review
- Group administrators can view pending requests
- Admins can approve or reject requests
- Approval process ensures proper group management

### Request Management
- Use `/v1/group/get_join_requests/` to view pending requests
- Use `/v1/group/accept_join_request/` to approve requests
- Requests are automatically deleted upon approval

## Request Tracking

### Timestamp
- Each request includes creation timestamp
- Enables tracking of request age
- Helps with request management

### Status Management
- Requests start as pending
- Status changes based on admin action
- Completed requests are removed from system

## Security Considerations

### Access Control
- Users can only request to join groups
- Cannot force membership without approval
- Maintains group security and control

### Request Validation
- Prevents duplicate requests
- Validates group existence
- Ensures proper request process

## Integration Notes

### Group Discovery
- Users can discover groups via `/v1/group/get_list/`
- Use group names to send join requests
- Enables user-initiated group membership

### Admin Workflow
- Admins receive join requests to review
- Approval process maintains group control
- Structured membership management

## Notes

- Users can only send one join request per group
- Join requests require admin approval
- Users cannot be members of multiple groups
- Requests are automatically deleted upon approval
- Use this endpoint to request group membership
- Group administrators control the approval process
- Join requests provide structured membership management
