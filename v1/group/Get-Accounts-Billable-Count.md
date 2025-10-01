# Get Accounts Billable Count

```HTTP
POST /v1/group/get_accounts_billable_count/
```

Retrieves the count of billable user accounts in an API group. This endpoint provides billing and usage metrics for group administrators to track group size and associated costs.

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
  "api_group_name": "string"
}
```

### Parameters

- **api_group_name** (string, required): Name of the API group to get billable count for

## Response

### Success Response (200 OK)

```json
{
  "count": 25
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
curl -X POST https://fennel.network/api/v1/group/get_accounts_billable_count/ \
  -H "Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b" \
  -H "Content-Type: application/json" \
  -d '{
    "api_group_name": "humanitarian_org"
  }'
```

## Processing Flow

1. **Group Lookup**: Finds the API group by name
2. **Admin Check**: Verifies the authenticated user is a group admin
3. **User Count**: Counts all users in the group's user list
4. **Response**: Returns the total count of billable users

## Billing Information

### Billable Users
- **Count**: Total number of users in the group
- **Billing**: Each user account may be subject to billing
- **Usage**: Count reflects current group membership

### Group Size
- **Members**: All users in the group are counted
- **Admins**: Administrators are included in the count
- **Active**: Only active group members are counted

## Use Cases

### Billing Management
- Track group size for billing purposes
- Monitor user count for cost calculations
- Generate billing reports and invoices

### Resource Planning
- Plan for group growth and expansion
- Monitor group size trends
- Allocate resources based on user count

### Administrative Functions
- Monitor group membership levels
- Track group growth over time
- Maintain appropriate group sizes

## Error Conditions

### Insufficient Privileges
```json
{
  "message": "You are not admin of this api group"
}
```
**Cause**: The authenticated user is not an administrator of the specified group

### Group Not Found
```json
{
  "detail": "Not found."
}
```
**Cause**: The specified group name does not exist

## Integration with Group Management

### User Management
- Count reflects current group membership
- Changes when users are added or removed
- Real-time count of group members

### Billing Systems
- Use count for billing calculations
- Track group size for cost management
- Monitor usage and growth patterns

## Security Considerations

### Access Control
- Only group admins can view billing counts
- Sensitive billing information is protected
- Admin privileges are strictly enforced

### Data Privacy
- Count information is administrative data
- Should be handled appropriately
- Consider privacy implications

## Notes

- Only group administrators can view billable counts
- Count reflects current group membership
- Includes all users in the group (members and admins)
- Use for billing and resource planning purposes
- Count changes as group membership changes
- This endpoint provides essential billing and usage metrics
