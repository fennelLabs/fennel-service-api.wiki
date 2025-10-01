# Remove Admin from Group

```HTTP
POST /v1/group/remove_admin/
```

Removes administrative privileges from a user within an API group. This endpoint allows existing group administrators to revoke admin status from other administrators.

## Authentication

This endpoint requires authentication. Include your token in the Authorization header:

```
Authorization: Token your_auth_token_here
```

## Prerequisites

- User must be an admin of the specified API group
- Target user must be a member of the group
- Target user must currently be an admin

## Request Body

```json
{
  "username": "string",
  "api_group_name": "string"
}
```

### Parameters

- **username** (string, required): Username of the user to remove admin privileges from
- **api_group_name** (string, required): Name of the API group

## Response

### Success Response (200 OK)

```json
{
  "status": "Admin privileges removed successfully"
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

```json
{
  "message": "User not admin of this api group"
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
curl -X POST https://fennel.network/api/v1/group/remove_admin/ \
  -H "Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b" \
  -H "Content-Type: application/json" \
  -d '{
    "username": "former_admin",
    "api_group_name": "humanitarian_org"
  }'
```

## Processing Flow

1. **User Lookup**: Finds the target user by username
2. **Group Lookup**: Finds the API group by name
3. **Admin Check**: Verifies the authenticated user is a group admin
4. **Membership Check**: Confirms the target user is a group member
5. **Admin Status Check**: Verifies the user is currently an admin
6. **Demotion**: Removes user from the group's admin list
7. **Persistence**: Saves changes to the database
8. **Response**: Returns success confirmation

## Permission Requirements

### Admin Privileges
- Only existing group administrators can demote other admins
- Non-admin users cannot revoke admin privileges
- Admin status is verified before demotion

### Group Membership
- Target user must be a member of the group
- Cannot demote users who are not in the group
- Validates membership before demotion

### Admin Status
- Target user must currently be an admin
- Cannot demote users who are not administrators
- Ensures proper admin list management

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
**Cause**: The target user is not a member of the group

### Not an Admin
```json
{
  "message": "User not admin of this api group"
}
```
**Cause**: The target user is not currently an administrator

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

### Administrative Changes
- Remove admin privileges from users who no longer need them
- Adjust administrative responsibilities based on roles
- Maintain appropriate admin-to-member ratios

### Security Management
- Revoke admin access for security reasons
- Remove privileges from users who have left administrative roles
- Clean up admin lists for security audits

### Role Transitions
- Demote users who are changing roles
- Remove temporary admin privileges
- Adjust admin structure based on organizational changes

## Impact of Demotion

### Privilege Loss
- User loses administrative privileges immediately
- Cannot add or remove group members
- Cannot promote or demote other users
- Cannot generate or manage group keypairs
- Cannot approve join requests

### Retained Access
- User remains a group member
- Can still use group resources
- Retains access to group messages
- Can participate in group operations

## Security Considerations

### Privilege Revocation
- Admin demotion is immediate and permanent
- User loses all administrative capabilities
- Should be used carefully and responsibly

### Access Control
- Strict admin privilege checking
- Prevents unauthorized privilege revocation
- Ensures only authorized personnel can demote admins

## Best Practices

### Administrative Management
- Document reasons for admin demotion
- Maintain audit trails of privilege changes
- Consider the impact on group management

### Communication
- Inform users of privilege changes
- Explain reasons for administrative changes
- Maintain transparency in group management

## Notes

- Only existing group administrators can demote other admins
- Target user must be a group member and current admin
- Admin demotion is immediate and permanent
- Demoted users retain group membership but lose admin privileges
- Use this endpoint carefully as it affects group management capabilities
- Consider the impact on group administrative structure
- Demoted users can be promoted again if needed
- Group should maintain at least one administrator
