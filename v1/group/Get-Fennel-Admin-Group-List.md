# Get Fennel Admin Group List

```HTTP
GET /v1/group/fennel_admin/get_list/
```

Retrieves detailed information about API groups for Fennel administrators. This endpoint provides comprehensive group data including member lists, admin lists, and usage statistics.

## Authentication

This endpoint requires authentication. Include your token in the Authorization header:

```
Authorization: Token your_auth_token_here
```

## Prerequisites

- User must have Fennel administrator privileges
- Restricted to system administrators only

## Request Body

This endpoint does not require a request body.

## Response

### Success Response (200 OK)

```json
[
  {
    "active": true,
    "user_list": [
      {
        "username": "admin_user",
        "email": "admin@humanitarian.org"
      },
      {
        "username": "member1",
        "email": "member1@humanitarian.org"
      },
      {
        "username": "member2",
        "email": "member2@humanitarian.org"
      }
    ],
    "admin_list": [
      {
        "username": "admin_user",
        "email": "admin@humanitarian.org"
      },
      {
        "username": "senior_admin",
        "email": "senior@humanitarian.org"
      }
    ],
    "request_count": 150,
    "email": "admin@humanitarian.org",
    "api_group_name": "humanitarian_org"
  },
  {
    "active": false,
    "user_list": [
      {
        "username": "emergency_admin",
        "email": "admin@emergency.gov"
      }
    ],
    "admin_list": [
      {
        "username": "emergency_admin",
        "email": "admin@emergency.gov"
      }
    ],
    "request_count": 25,
    "email": "admin@emergency.gov",
    "api_group_name": "emergency_services"
  }
]
```

### Error Response (403 Forbidden)

```json
{
  "detail": "You do not have permission to perform this action."
}
```

## Example Usage

```bash
curl -X GET https://fennel.network/api/v1/group/fennel_admin/get_list/ \
  -H "Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b"
```

## Response Structure

Each group in the response contains:

### Group Status
- **active** (boolean): Whether the group is currently active
- **api_group_name** (string): Name of the API group
- **email** (string): Contact email for the group

### User Management
- **user_list** (array): All members of the group
  - **username** (string): User's username
  - **email** (string): User's email address
- **admin_list** (array): All administrators of the group
  - **username** (string): Admin's username
  - **email** (string): Admin's email address

### Usage Statistics
- **request_count** (integer): Total number of API requests made by the group

## Administrative Features

### System Overview
- View all groups in the system
- Monitor group activity and status
- Track usage patterns and statistics

### User Management
- See complete member lists for each group
- Identify group administrators
- Monitor group composition

### Usage Analytics
- Track API request volumes
- Monitor group activity levels
- Identify high-usage groups

## Permission Requirements

### Fennel Admin Access
- Requires `fennel_admin_only` decorator
- Restricted to system administrators
- Provides full system visibility

### Data Access
- Complete group information
- All user and admin details
- Usage statistics and metrics

## Use Cases

### System Administration
- Monitor all groups in the system
- Track group usage and activity
- Identify inactive or problematic groups

### User Support
- Assist with group management issues
- Provide user account information
- Resolve group-related problems

### Analytics and Reporting
- Generate usage reports
- Analyze group activity patterns
- Monitor system-wide metrics

### Compliance and Auditing
- Audit group memberships
- Track administrative changes
- Monitor system access patterns

## Security Considerations

### Sensitive Information
- Exposes all user email addresses
- Shows complete group memberships
- Reveals usage statistics

### Access Control
- Strictly limited to Fennel administrators
- Requires elevated privileges
- Should be used responsibly

## Data Privacy

### User Information
- Email addresses are included
- Usernames are visible
- Group memberships are exposed

### Usage Data
- Request counts are tracked
- Activity patterns are visible
- No detailed request logs

## Notes

- Only returns groups where the authenticated user is a member
- Includes both active and inactive groups
- Provides comprehensive administrative view
- Requires Fennel administrator privileges
- Used for system monitoring and administration
- Should be accessed only by authorized personnel
