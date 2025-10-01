# Add User to Group

```HTTP
POST /v1/group/add_user/
```

Adds a user to an existing API group. This endpoint allows group administrators to add new members to their group, expanding the group's capabilities and access.

## Authentication

This endpoint requires authentication. Include your token in the Authorization header:

```
Authorization: Token your_auth_token_here
```

## Request Body

```json
{
  "username": "string",
  "api_group_name": "string"
}
```

### Parameters

- **username** (string, required): Username of the user to add to the group
- **api_group_name** (string, required): Name of the API group to add the user to

## Response

### Success Response (200 OK)

```json
{
  "status": "User added successfully"
}
```

### Error Response (400 Bad Request)

```json
{
  "message": "User already has an api group"
}
```

```json
{
  "message": "User already in this api group"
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
curl -X POST https://fennel.network/api/v1/group/add_user/ \
  -H "Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b" \
  -H "Content-Type: application/json" \
  -d '{
    "username": "newmember",
    "api_group_name": "humanitarian_org"
  }'
```

## Processing Flow

1. **User Lookup**: Finds the user by username
2. **Group Lookup**: Finds the API group by name
3. **Validation**: Checks if user is already in a group
4. **Membership Check**: Verifies user is not already in this group
5. **Addition**: Adds user to the group's user list
6. **Persistence**: Saves changes to the database
7. **Response**: Returns success confirmation

## Constraints

### User Limitations
- Each user can only belong to one API group
- Users cannot be in multiple groups simultaneously
- Must be a valid, existing user account

### Group Requirements
- Group must exist and be active
- User must not already be a member
- No duplicate memberships allowed

## Error Conditions

### User Already in Group
```json
{
  "message": "User already in this api group"
}
```
**Cause**: The specified user is already a member of the group

### User in Different Group
```json
{
  "message": "User already has an api group"
}
```
**Cause**: The user is already a member of a different group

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

### Group Expansion
- Add new team members to existing groups
- Expand group capabilities with additional users
- Grow organizational access

### User Onboarding
- Add newly registered users to appropriate groups
- Integrate new team members into existing workflows
- Provide access to group resources

### Administrative Management
- Manage group membership from administrative interfaces
- Bulk add users to groups
- Maintain group composition

## Security Considerations

### Access Control
- No explicit admin check in the endpoint
- Relies on authentication and group existence
- Should be used responsibly by group administrators

### User Validation
- Validates user existence before addition
- Prevents adding non-existent users
- Ensures data integrity

## Integration Notes

### Group Membership
- Added users gain access to group resources
- Can participate in group-based operations
- Eligible for group cryptographic operations

### API Access
- Users inherit group API access patterns
- Can use group-specific endpoints
- Subject to group rate limiting

## Notes

- Users can only belong to one group at a time
- Adding a user to a group is immediate
- No approval process required for direct addition
- Use join requests for user-initiated group joining
- Group membership affects access to group-specific features
- Added users can immediately use group resources
