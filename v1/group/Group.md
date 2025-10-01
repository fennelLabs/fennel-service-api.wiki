# API Group Management

The Fennel API provides comprehensive group management capabilities for multi-user organizations. These endpoints handle API group creation, user management, cryptographic keypairs, and permission controls for secure group-based operations.

## Overview

The Group endpoints allow organizations to:
- Create and manage API groups for multi-user access
- Add and remove users from groups
- Manage admin permissions and roles
- Generate and manage group cryptographic keypairs
- Handle join requests and membership approval
- Track group usage and billing metrics

## Available Endpoints

### Group Management
- **[Create Group](Create-Group)** - Create a new API group
- **[Get Group List](Get-Group-List)** - List all available groups
- **[Get Fennel Admin Group List](Get-Fennel-Admin-Group-List)** - Admin view of groups

### User Management
- **[Add User to Group](Add-User-to-Group)** - Add user to existing group
- **[Remove User from Group](Remove-User-from-Group)** - Remove user from group
- **[Get Group Users](Get-Group-Users)** - List all users in a group

### Admin Management
- **[Add Admin to Group](Add-Admin-to-Group)** - Grant admin privileges
- **[Remove Admin from Group](Remove-Admin-from-Group)** - Revoke admin privileges

### Cryptographic Operations
- **[Generate Group Keypair](Generate-Group-Keypair)** - Create group encryption keys
- **[Get Group Keypair](Get-Group-Keypair)** - Retrieve group encryption keys

### Join Requests
- **[Send Join Request](Send-Join-Request)** - Request to join a group
- **[Get Join Requests](Get-Join-Requests)** - View pending join requests
- **[Accept Join Request](Accept-Join-Request)** - Approve join request

### Analytics & Metrics
- **[Get Accounts Billable Count](Get-Accounts-Billable-Count)** - Count billable users
- **[Get API Group Requests Count](Get-API-Group-Requests-Count)** - Count API requests

## Authentication

All Group endpoints require Knox token authentication:

```
Authorization: Token your_auth_token_here
```

## Permission Levels

### User Permissions
- **Group Members**: Can view group information and send join requests
- **Group Admins**: Can manage users, admins, and cryptographic keys
- **Fennel Admins**: Can view all groups and system-wide metrics

## Group Structure

### APIGroup Model
```json
{
  "id": 1,
  "name": "humanitarian_org",
  "email": "admin@humanitarian.org",
  "active": true,
  "api_key": "abc123...",
  "api_secret": "def456...",
  "request_counter": 150,
  "public_diffie_hellman_key": "04a1b2c3...",
  "private_diffie_hellman_key": "1a2b3c4d..."
}
```

### User Lists
- **user_list**: All members of the group
- **admin_list**: Users with administrative privileges

## Usage Flow

### 1. Create a Group
```bash
curl -X POST https://fennel.network/api/v1/group/create/ \
  -H "Authorization: Token your_token" \
  -d '{
    "api_group_name": "my_organization",
    "email": "admin@myorg.com"
  }'
```

### 2. Add Users
```bash
curl -X POST https://fennel.network/api/v1/group/add_user/ \
  -H "Authorization: Token your_token" \
  -d '{
    "api_group_name": "my_organization",
    "username": "newuser"
  }'
```

### 3. Generate Group Keys
```bash
curl -X POST https://fennel.network/api/v1/group/generate_keypair/ \
  -H "Authorization: Token your_token" \
  -d '{
    "api_key": "your_group_api_key"
  }'
```

### 4. Manage Join Requests
```bash
# Send join request
curl -X POST https://fennel.network/api/v1/group/send_join_request/ \
  -H "Authorization: Token your_token" \
  -d '{
    "api_group_name": "my_organization"
  }'

# Accept join request (admin only)
curl -X POST https://fennel.network/api/v1/group/accept_join_request/ \
  -H "Authorization: Token your_token" \
  -d '{
    "join_request_id": 123
  }'
```

## Key Features

### Group-Based Encryption
- Groups can generate shared cryptographic keypairs
- Enables encrypted communication within groups
- Keys are used for WhiteFlag message encryption
- Supports group-to-group encrypted messaging

### Permission Management
- Hierarchical permission system (User → Admin → Fennel Admin)
- Admins can manage group membership
- Users can request to join groups
- Fennel admins have system-wide access

### API Key Management
- Each group gets unique API key and secret
- Keys are used for group authentication
- Enables rate limiting and usage tracking
- Supports group-specific API access controls

## Security Considerations

- **API Keys**: Store securely and rotate regularly
- **Admin Privileges**: Grant carefully and monitor usage
- **Join Requests**: Review before approval
- **Cryptographic Keys**: Generated securely via Fennel CLI service

## Dependencies

The Group endpoints rely on:
- **Knox Authentication**: For secure API access
- **Fennel CLI Service**: For cryptographic key generation
- **PostgreSQL Database**: For group and user storage
- **Email Service**: For notifications and alerts

## Integration with Other Systems

### WhiteFlag Protocol
- Group keys enable encrypted WhiteFlag messages
- Supports group-to-group secure communication
- Maintains WhiteFlag protocol compliance

### Fennel Blockchain
- Group operations are logged for audit trails
- Supports blockchain-based group verification
- Enables decentralized group management

### Message System
- Groups can send private messages to each other
- Supports group-based message visibility
- Enables secure group communications
