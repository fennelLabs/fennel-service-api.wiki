# Get API Group Requests Count

```HTTP
POST /v1/group/get_api_group_requests_count/
```

Retrieves the total count of API requests made by an API group. This endpoint provides usage statistics and activity metrics for group administrators to monitor group API usage.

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

- **api_group_name** (string, required): Name of the API group to get request count for

## Response

### Success Response (200 OK)

```json
{
  "count": 150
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
curl -X POST https://fennel.network/api/v1/group/get_api_group_requests_count/ \
  -H "Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b" \
  -H "Content-Type: application/json" \
  -d '{
    "api_group_name": "humanitarian_org"
  }'
```

## Processing Flow

1. **Group Lookup**: Finds the API group by name
2. **Admin Check**: Verifies the authenticated user is a group admin
3. **Request Count**: Retrieves the group's request counter value
4. **Response**: Returns the total count of API requests

## Usage Statistics

### Request Counter
- **Count**: Total number of API requests made by the group
- **Tracking**: Incremented with each API request
- **Usage**: Provides activity and usage metrics

### Group Activity
- **Monitoring**: Track group API usage patterns
- **Analytics**: Understand group activity levels
- **Billing**: May be used for usage-based billing

## Use Cases

### Usage Monitoring
- Track group API usage and activity
- Monitor group request patterns
- Identify high-usage periods

### Billing and Analytics
- Generate usage reports for billing
- Analyze group activity trends
- Monitor resource consumption

### Administrative Functions
- Monitor group activity levels
- Track usage patterns over time
- Maintain appropriate usage levels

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

### Activity Tracking
- Count reflects total group API usage
- Incremented with each API request
- Provides comprehensive usage metrics

### Billing Systems
- Use count for usage-based billing
- Track group activity for cost management
- Monitor usage patterns and trends

## Security Considerations

### Access Control
- Only group admins can view request counts
- Usage statistics are administrative data
- Admin privileges are strictly enforced

### Data Privacy
- Count information is administrative data
- Should be handled appropriately
- Consider privacy implications

## Notes

- Only group administrators can view request counts
- Count reflects total API requests made by the group
- Use for monitoring group activity and usage
- May be used for billing and analytics purposes
- Count is incremented with each API request
- This endpoint provides essential usage and activity metrics
