# Get Messages

```HTTP
GET /v1/messages/get_messages/
```

Retrieves all messages received by the authenticated user. This endpoint returns a list of all private messages where the authenticated user is the receiver, including message content, sender information, timestamps, and read status.

## Authentication

This endpoint requires authentication.

**Authentication Type**: Token Authentication  
**Required**: Valid user token  
**User Requirements**: User must be authenticated and have a valid account

## Request Body

This endpoint does not require a request body.

## Response

### Success Response (200 OK)

```json
[
    {
        "sender": "alice",
        "receiver": "bob",
        "message": "Hello, how are you?",
        "timestamp": "2025-09-28T10:30:00Z",
        "read": false
    },
    {
        "sender": "charlie",
        "receiver": "bob",
        "message": "Meeting at 3 PM today",
        "timestamp": "2025-09-28T09:15:00Z",
        "read": true
    }
]
```

**Response Fields:**
- `sender` (string): Username of the message sender
- `receiver` (string): Username of the message recipient (always the authenticated user)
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

## Example Usage

### Retrieve All Received Messages

```bash
curl -X GET https://fennel.network/api/v1/messages/get_messages/ \
  -H "Authorization: Token your_auth_token_here" \
  -H "Content-Type: application/json"
```

### Success Response Example

```json
[
    {
        "sender": "alice",
        "receiver": "bob",
        "message": "Hello, how are you?",
        "timestamp": "2025-09-28T10:30:00Z",
        "read": false
    },
    {
        "sender": "charlie",
        "receiver": "bob",
        "message": "Meeting at 3 PM today",
        "timestamp": "2025-09-28T09:15:00Z",
        "read": true
    }
]
```

### Empty Response Example

```json
[]
```

## Processing Flow

1. **Authentication Validation**: Verifies the provided authentication token
2. **User Identification**: Identifies the authenticated user
3. **Message Retrieval**: Queries the database for messages where the user is the receiver
4. **Data Formatting**: Formats the message data for response
5. **Response**: Returns the list of received messages

## Message Ordering

Messages are returned in the order they were retrieved from the database. The default ordering is typically by timestamp (newest first), but this may vary depending on the database implementation.

## Use Cases

### Inbox Management
- View all received messages in one place
- Check for new unread messages
- Organize messages by sender or timestamp
- Track message read status

### Message Monitoring
- Monitor incoming messages
- Check for important communications
- Review message history
- Track communication patterns

### Application Integration
- Build inbox functionality in applications
- Create notification systems
- Implement message management interfaces
- Develop chat applications

## Error Handling

### Common Error Scenarios

#### Invalid Authentication Token
```json
{
    "detail": "Invalid token."
}
```
**Resolution**: Provide a valid authentication token

#### Expired Token
```json
{
    "detail": "Invalid token."
}
```
**Resolution**: Refresh the authentication token

#### User Not Found
```json
{
    "detail": "Invalid token."
}
```
**Resolution**: Ensure the user account exists and is active

## Integration Notes

### Database Query
The endpoint performs the following database operation:
```python
PrivateMessage.objects.filter(receiver=request.user)
```

### Response Format
- **Array Format**: Returns an array of message objects
- **Empty Array**: Returns `[]` when no messages are found
- **Consistent Structure**: All messages follow the same response format

### Performance Considerations
- **Database Indexing**: Ensure proper indexing on receiver and timestamp fields
- **Pagination**: Consider implementing pagination for users with many messages
- **Caching**: Cache frequently accessed messages for improved performance

## Security Considerations

### Access Control
- **User Isolation**: Users can only access their own received messages
- **Authentication Required**: All requests must include valid authentication
- **Token Validation**: Authentication tokens are validated on every request

### Data Privacy
- **Message Privacy**: Messages are only accessible to the receiver
- **No Public Access**: Messages are not publicly accessible
- **Secure Transmission**: All communication over HTTPS

## Best Practices

### Client Implementation
- **Error Handling**: Implement proper error handling for authentication failures
- **Empty State**: Handle empty message lists gracefully
- **Real-time Updates**: Consider implementing real-time message updates
- **Caching**: Cache messages locally for improved user experience

### Performance Optimization
- **Pagination**: Implement pagination for large message lists
- **Lazy Loading**: Load messages on demand
- **Background Refresh**: Refresh messages in the background
- **Offline Support**: Cache messages for offline access

## Notes

- This endpoint returns all received messages for the authenticated user
- Messages are returned in database order (typically newest first)
- The `read` field indicates whether the message has been read
- Empty arrays are returned when no messages are found
- All timestamps are in ISO 8601 format
- Message content is limited to 4096 characters
- This endpoint is optimized for inbox-style message retrieval
- Consider implementing pagination for users with many messages
- The endpoint provides a foundation for building message management interfaces
