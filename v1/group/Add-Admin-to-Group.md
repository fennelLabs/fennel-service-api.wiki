# Add Admin to Group

```HTTP
POST /v1/group/add_admin/
```

Promotes a user to administrator status within an API group. This endpoint allows existing group administrators to grant administrative privileges to other group members.

## Authentication

This endpoint requires authentication. Include your token in the Authorization header:

```
Authorization: Token your_auth_token_here
```

## Prerequisites

- User must be an admin of the specified API group
- Target user must be a member of the group
- Target user must not already be an admin

## Request Body

```json
{
  "username": "string",
  "api_group_name": "string"
}
```

### Parameters

- **username** (string, required): Username of the user to promote to admin
- **api_group_name** (string, required): Name of the API group

## Response

### Success Response (200 OK)

```json
{
  "status": "User promoted to admin successfully"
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
  "message": "User already admin of this api group"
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
curl -X POST https://fennel.network/api/v1/group/add_admin/ \
  -H "Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b" \
  -H "Content-Type: application/json" \
  -d '{
    "username": "senior_member",
    "api_group_name": "humanitarian_org"
  }'
```

## Processing Flow

1. **User Lookup**: Finds the target user by username
2. **Group Lookup**: Finds the API group by name
3. **Admin Check**: Verifies the authenticated user is a group admin
4. **Membership Check**: Confirms the target user is a group member
5. **Admin Status Check**: Verifies the user is not already an admin
6. **Promotion**: Adds user to the group's admin list
7. **Persistence**: Saves changes to the database
8. **Response**: Returns success confirmation

## Permission Requirements

### Admin Privileges
- Only existing group administrators can promote users
- Non-admin users cannot grant admin privileges
- Admin status is verified before promotion

### Group Membership
- Target user must be a member of the group
- Cannot promote users who are not in the group
- Validates membership before promotion

### Admin Status
- Target user must not already be an admin
- Prevents duplicate admin assignments
- Ensures clean admin list management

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

### Already Admin
```json
{
  "message": "User already admin of this api group"
}
```
**Cause**: The target user is already an administrator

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

### Administrative Delegation
- Promote trusted members to admin status
- Distribute administrative responsibilities
- Enable multiple administrators for redundancy

### Role Management
- Grant admin privileges to senior team members
- Promote users based on organizational roles
- Maintain appropriate admin-to-member ratios

### Administrative Succession
- Prepare for administrative transitions
- Ensure continuity of group management
- Train new administrators

## Admin Privileges

### New Admin Capabilities
Promoted users gain the ability to:
- Add and remove group members
- Promote and demote other users
- Generate and manage group keypairs
- Approve join requests
- Access group analytics and metrics

### Administrative Functions
- Manage group membership
- Control group access and permissions
- Handle group cryptographic operations
- Monitor group usage and activity

## Security Considerations

### Privilege Escalation
- Admin promotion grants significant privileges
- Should be used carefully and responsibly
- Consider the implications of admin access

### Access Control
- Strict admin privilege checking
- Prevents unauthorized privilege escalation
- Ensures only authorized personnel can promote users

## Best Practices

### Admin Selection
- Choose trustworthy and responsible users
- Consider organizational hierarchy and roles
- Ensure admins understand their responsibilities

### Documentation
- Keep track of admin promotions
- Document reasons for admin status changes
- Maintain audit trails of administrative actions

## Notes

- Only existing group administrators can promote users
- Target user must be a group member before promotion
- Admin promotion is immediate and permanent
- Promoted users gain full administrative privileges
- Use this endpoint carefully as admin privileges are powerful
- Consider the security implications of multiple administrators
- Admins can manage other admins (including demotion)
- Group should maintain appropriate admin-to-member ratios
