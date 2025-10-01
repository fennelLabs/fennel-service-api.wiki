# Create Group

```HTTP
POST /v1/group/create/
```

Creates a new API group for multi-user organization access. This endpoint establishes a new group with the authenticated user as the initial admin and generates unique API credentials.

## Authentication

This endpoint requires authentication. Include your token in the Authorization header:

```
Authorization: Token your_auth_token_here
```

## Request Body

```json
{
  "api_group_name": "string",
  "email": "string"
}
```

### Parameters

- **api_group_name** (string, required): Unique name for the API group
- **email** (string, required): Contact email for the group administrator

## Response

### Success Response (200 OK)

```json
{
  "api_key": "a1b2c3d4e5f6789012345678901234567890abcdef1234567890abcdef123456",
  "api_secret": "f1e2d3c4b5a6978012345678901234567890abcdef1234567890abcdef123456",
  "api_group_name": "humanitarian_org"
}
```

### Error Response (400 Bad Request)

```json
{
  "message": "You already have an api group"
}
```

```json
{
  "message": "Api Group already exists"
}
```

```json
{
  "error": {
    "api_group_name": ["This field is required."],
    "email": ["Enter a valid email address."]
  }
}
```

## Example Usage

```bash
curl -X POST https://fennel.network/api/v1/group/create/ \
  -H "Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b" \
  -H "Content-Type: application/json" \
  -d '{
    "api_group_name": "humanitarian_org",
    "email": "admin@humanitarian.org"
  }'
```

## Processing Flow

1. **Validation**: Validates the request data and checks for existing groups
2. **Group Creation**: Creates new APIGroup record in the database
3. **Admin Assignment**: Adds the authenticated user as the first admin
4. **User Assignment**: Adds the authenticated user as the first member
5. **API Key Generation**: Generates unique 64-character API key and secret
6. **Notification**: Sends email notification to system administrators
7. **Response**: Returns the generated API credentials

## Group Setup

After successful creation, the group will have:
- **Name**: As specified in the request
- **Email**: Contact email for the group
- **Admin**: The authenticated user becomes the first admin
- **Members**: The authenticated user becomes the first member
- **API Key**: 64-character hexadecimal string for authentication
- **API Secret**: 64-character hexadecimal string for authentication
- **Active Status**: Set to `true` by default
- **Request Counter**: Initialized to 0

## Constraints

### User Limitations
- Each user can only create one API group
- Users cannot create multiple groups

### Group Name Uniqueness
- Group names must be unique across the system
- Case-sensitive matching is used
- No duplicate names are allowed

### Email Validation
- Must be a valid email address format
- Used for administrative notifications
- Should be accessible for group management

## Security Features

### API Key Generation
- Uses cryptographically secure random generation
- 64-character hexadecimal strings (256-bit entropy)
- Keys are unique and unpredictable
- Stored securely in the database

### Admin Privileges
- Creator automatically becomes group admin
- Admins can manage group membership
- Admins can generate cryptographic keypairs
- Admins can approve join requests

## Email Notifications

Upon successful group creation, an email is sent to system administrators containing:
- Group name
- Contact email
- Creation timestamp
- Creator information

## Next Steps

After creating a group, you can:

1. **Add Users**: Use `/v1/group/add_user/` to add members
2. **Generate Keys**: Use `/v1/group/generate_keypair/` for encryption
3. **Manage Admins**: Use `/v1/group/add_admin/` to grant privileges
4. **Handle Requests**: Use `/v1/group/get_join_requests/` to manage requests

## Notes

- The API key and secret should be stored securely
- These credentials are used for group-specific API operations
- The group creator automatically becomes both admin and member
- Group names should be descriptive and professional
- Email addresses are used for administrative communications
- Groups are active by default and ready for immediate use
