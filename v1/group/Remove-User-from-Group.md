# Remove User from Group

```HTTP
POST /v1/group/remove_user/
```

Removes a user from an API group. This endpoint allows group administrators to remove members from their group, revoking their access to group resources and capabilities.

## Authentication

This endpoint requires authentication. Include your token in the Authorization header:

```
Authorization: Token your_auth_token_here
```

## Prerequisites

- User must be an admin of the specified API group
- Group must exist and be active

## Request Body

```json
{
  "username": "string",
  "api_group_name": "string"
}
```

### Parameters

- **username** (string, required): Username of the user to remove from the group
- **api_group_name** (string, required): Name of the API group to remove the user from

## Response

### Success Response (200 OK)

```json
{
  "status": "User removed successfully"
}
```

### Error Response (400 Bad Request)

```json
{
  "message": "You are not admin of this api group"
}
```

```json
{
  "message": "User not in this api group"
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
curl -X POST https://fennel.network/api/v1/group/remove_user/ \
  -H "Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b" \
  -H "Content-Type: application/json" \
  -d '{
    "username": "former_member",
    "api_group_name": "humanitarian_org"
  }'
```

## Processing Flow

1. **User Lookup**: Finds the user by username
2. **Group Lookup**: Finds the API group by name
3. **Admin Check**: Verifies the authenticated user is a group admin
4. **Membership Check**: Confirms the user is actually in the group
5. **Removal**: Removes user from the group's user list
6. **Persistence**: Saves changes to the database
7. **Response**: Returns success confirmation

## Permission Requirements

### Admin Privileges
- Only group administrators can remove users
- Non-admin users cannot remove group members
- Admin status is verified before removal

### Group Membership
- User must be a member of the group to be removed
- Cannot remove users who are not in the group
- Validates membership before removal

## Error Conditions

### Insufficient Privileges
```json
{
  "message": "You are not admin of this api group"
}
```
**Cause**: The authenticated user is not an administrator of the specified group

### User Not in Group
```json
{
  "message": "User not in this api group"
}
```
**Cause**: The specified user is not a member of the group

### User Not Found
```json
{
  "detail": "Not found."
}
```
**Cause**: The specified username does not exist

### Group Not Found
```json
{
  "detail": "Not found."
}
```
**Cause**: The specified group name does not exist

## Use Cases

### User Offboarding
- Remove users who are leaving the organization
- Revoke access for terminated employees
- Clean up group membership

### Access Management
- Remove users who no longer need group access
- Adjust group composition based on roles
- Maintain appropriate group membership

### Administrative Control
- Manage group membership from admin interfaces
- Remove problematic or inactive users
- Maintain group security and access control

## Security Considerations

### Admin Verification
- Strict admin privilege checking
- Prevents unauthorized user removal
- Ensures only authorized personnel can remove users

### Immediate Effect
- User removal is immediate
- Access to group resources is revoked instantly
- No grace period for removed users

## Impact of Removal

### Access Revocation
- User loses access to group resources
- Cannot use group-specific API endpoints
- Removed from group-based operations

### Cryptographic Operations
- User can no longer participate in group encryption
- Group keypairs remain unchanged
- User's individual keys are unaffected

### Message Access
- User loses access to group messages
- Cannot send or receive group communications
- Historical access may be affected

## Notes

- Only group administrators can remove users
- User removal is immediate and permanent
- Removed users lose all group access immediately
- Use this endpoint carefully as removal cannot be easily undone
- Consider using join requests for user-initiated leaving
- Group administrators cannot remove themselves (use different endpoint)
- Removed users can request to rejoin the group later
