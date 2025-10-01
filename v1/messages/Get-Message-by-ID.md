# Get Message by ID

```HTTP
GET /v1/messages/get_message_by_id/<int:message_id>/
```

Retrieves a specific message by its unique identifier. This endpoint returns detailed information about a single message, including sender, receiver, content, timestamp, and read status.

## Authentication

This endpoint requires authentication.

**Authentication Type**: Token Authentication  
**Required**: Valid user token  
**User Requirements**: User must be authenticated and have a valid account

## URL Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `message_id` | integer | Yes | The unique identifier of the message to retrieve |

## Request Body

This endpoint does not require a request body.

## Response

### Success Response (200 OK)

```json
{
    "sender": "alice",
    "receiver": "bob",
    "message": "Hello, how are you doing?",
    "timestamp": "2025-09-28T10:30:00Z",
    "read": false
}
```

**Response Fields:**
- `sender` (string): Username of the message sender
- `receiver` (string): Username of the message recipient
- `message` (string): The message content
- `timestamp` (datetime): When the message was sent (ISO 8601 format)
- `read` (boolean): Whether the message has been read

### Error Response (401 Unauthorized)

```json
{
    "detail": "Invalid token."
}
```

**Error Conditions:**
- Missing or invalid authentication token
- Expired authentication token
- User account not found or disabled

### Error Response (404 Not Found)

```json
{
    "error": "Message not found"
}
```

**Error Conditions:**
- Message ID does not exist
- Message has been deleted
- Invalid message ID format

## Example Usage

### Retrieve Message by ID

```bash
curl -X GET https://fennel.network/api/v1/messages/get_message_by_id/123/ \
  -H "Authorization: Token your_auth_token_here" \
  -H "Content-Type: application/json"
```

### Success Response Example

```json
{
    "sender": "alice",
    "receiver": "bob",
    "message": "Hello, how are you doing?",
    "timestamp": "2025-09-28T10:30:00Z",
    "read": false
}
```

### Error Response Example

```json
{
    "error": "Message not found"
}
```

## Processing Flow

1. **Authentication Validation**: Verifies the provided authentication token
2. **User Identification**: Identifies the authenticated user
3. **Message ID Validation**: Validates the provided message ID
4. **Message Retrieval**: Queries the database for the specific message
5. **Access Control**: Ensures the user has access to the message
6. **Data Formatting**: Formats the message data for response
7. **Response**: Returns the message details or error

## Access Control

The endpoint implements access control to ensure users can only access messages they are involved in:
- **Sender Access**: Users can access messages they sent
- **Receiver Access**: Users can access messages they received
- **No Cross-Access**: Users cannot access messages between other users

## Use Cases

### Message Details
- View specific message content and metadata
- Access message details from message lists
- Retrieve message information for display
- Get complete message context

### Message Management
- Access individual messages for editing or deletion
- Retrieve message details for conversation threads
- View message metadata for organization
- Access message information for reporting

### Application Integration
- Build detailed message views in applications
- Implement message detail pages
- Create message management interfaces
- Develop conversation threading features

## Error Handling

### Common Error Scenarios

#### Invalid Authentication Token
```json
{
    "detail": "Invalid token."
}
```
**Resolution**: Provide a valid authentication token

#### Message Not Found
```json
{
    "error": "Message not found"
}
```
**Resolution**: Verify the message ID exists and is accessible

#### Invalid Message ID
```json
{
    "error": "Message not found"
}
```
**Resolution**: Ensure the message ID is a valid integer

#### Access Denied
```json
{
    "error": "Message not found"
}
```
**Resolution**: Ensure the user has access to the requested message

## Integration Notes

### Database Query
The endpoint performs the following database operation:
```python
PrivateMessage.objects.get(id=message_id)
```

### Response Format
- **Object Format**: Returns a single message object
- **Error Handling**: Returns appropriate error messages for various failure scenarios
- **Consistent Structure**: Message object follows the same format as list endpoints

### Performance Considerations
- **Database Indexing**: Ensure proper indexing on the message ID field
- **Access Control**: Implement efficient access control checks
- **Caching**: Cache frequently accessed messages for improved performance

## Security Considerations

### Access Control
- **User Isolation**: Users can only access messages they are involved in
- **Authentication Required**: All requests must include valid authentication
- **Token Validation**: Authentication tokens are validated on every request
- **Message Privacy**: Messages are only accessible to sender and receiver

### Data Privacy
- **No Cross-Access**: Users cannot access messages between other users
- **Secure Transmission**: All communication over HTTPS
- **Input Validation**: Message IDs are validated before database queries

## Best Practices

### Client Implementation
- **Error Handling**: Implement proper error handling for all error scenarios
- **Message Validation**: Validate message IDs before making requests
- **Caching**: Cache message details for improved user experience
- **Loading States**: Show loading states while fetching message details

### Performance Optimization
- **Efficient Queries**: Use efficient database queries for message retrieval
- **Caching**: Cache message details to reduce database load
- **Lazy Loading**: Load message details on demand
- **Background Refresh**: Refresh message details in the background

### User Experience
- **Error Messages**: Provide clear error messages for different failure scenarios
- **Loading Indicators**: Show loading indicators while fetching message details
- **Fallback Handling**: Handle cases where messages cannot be retrieved
- **Navigation**: Provide easy navigation back to message lists

## Comparison with Other Endpoints

| **Aspect** | **Get Message by ID** | **Get Messages** | **Get Sent Messages** |
|------------|----------------------|------------------|----------------------|
| **Purpose** | Retrieve specific message | Retrieve received messages | Retrieve sent messages |
| **Response** | Single message object | Array of messages | Array of messages |
| **Parameters** | Message ID required | None | None |
| **Use Case** | Message details | Inbox management | Sent message tracking |
| **Access Control** | Sender or receiver | Receiver only | Sender only |

## Notes

- This endpoint returns detailed information about a single message
- The message ID must be a valid integer
- Users can only access messages they are involved in (sender or receiver)
- The endpoint does not include the message ID in the response (use URL parameter for reference)
- All timestamps are in ISO 8601 format
- Message content is limited to 4096 characters
- This endpoint is optimized for retrieving specific message details
- Consider implementing caching for frequently accessed messages
- The endpoint provides a foundation for building detailed message views
- Use this endpoint in conjunction with list endpoints for complete message management
