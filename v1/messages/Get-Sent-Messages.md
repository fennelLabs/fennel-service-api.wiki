# Get Sent Messages

```HTTP
GET /v1/messages/get_sent_messages/
```

Retrieves all messages sent by the authenticated user. This endpoint returns a list of all private messages where the authenticated user is the sender, including message content, recipient information, timestamps, and read status.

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
        "sender": "bob",
        "receiver": "alice",
        "message": "Hello, how are you?",
        "timestamp": "2025-09-28T10:30:00Z",
        "read": false
    },
    {
        "sender": "bob",
        "receiver": "charlie",
        "message": "Meeting at 3 PM today",
        "timestamp": "2025-09-28T09:15:00Z",
        "read": true
    }
]
```

**Response Fields:**
- `sender` (string): Username of the message sender (always the authenticated user)
- `receiver` (string): Username of the message recipient
- `message` (string): The message content
- `timestamp` (datetime): When the message was sent (ISO 8601 format)
- `read` (boolean): Whether the message has been read by the recipient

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

### Retrieve All Sent Messages

```bash
curl -X GET https://fennel.network/api/v1/messages/get_sent_messages/ \
  -H "Authorization: Token your_auth_token_here" \
  -H "Content-Type: application/json"
```

### Success Response Example

```json
[
    {
        "sender": "bob",
        "receiver": "alice",
        "message": "Hello, how are you?",
        "timestamp": "2025-09-28T10:30:00Z",
        "read": false
    },
    {
        "sender": "bob",
        "receiver": "charlie",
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
3. **Message Retrieval**: Queries the database for messages where the user is the sender
4. **Data Formatting**: Formats the message data for response
5. **Response**: Returns the list of sent messages

## Message Ordering

Messages are returned in the order they were retrieved from the database. The default ordering is typically by timestamp (newest first), but this may vary depending on the database implementation.

## Use Cases

### Sent Message Tracking
- View all messages you have sent
- Track which messages have been read by recipients
- Review your communication history
- Monitor message delivery status

### Communication Management
- Keep track of conversations you've initiated
- Review sent messages for reference
- Organize sent messages by recipient
- Track communication patterns

### Application Integration
- Build sent message functionality in applications
- Create message management interfaces
- Implement conversation tracking
- Develop chat application features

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
PrivateMessage.objects.filter(sender=request.user)
```

### Response Format
- **Array Format**: Returns an array of message objects
- **Empty Array**: Returns `[]` when no messages are found
- **Consistent Structure**: All messages follow the same response format

### Performance Considerations
- **Database Indexing**: Ensure proper indexing on sender and timestamp fields
- **Pagination**: Consider implementing pagination for users with many sent messages
- **Caching**: Cache frequently accessed messages for improved performance

## Security Considerations

### Access Control
- **User Isolation**: Users can only access their own sent messages
- **Authentication Required**: All requests must include valid authentication
- **Token Validation**: Authentication tokens are validated on every request

### Data Privacy
- **Message Privacy**: Sent messages are only accessible to the sender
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

### User Experience
- **Read Status**: Use the read status to show message delivery confirmation
- **Timestamp Display**: Display timestamps in user-friendly format
- **Message Organization**: Organize messages by recipient or date
- **Search Functionality**: Implement search within sent messages

## Comparison with Get Messages

| **Aspect** | **Get Messages** | **Get Sent Messages** |
|------------|------------------|----------------------|
| **Purpose** | Retrieve received messages | Retrieve sent messages |
| **User Role** | User as receiver | User as sender |
| **Read Status** | Whether user has read | Whether recipient has read |
| **Use Case** | Inbox management | Sent message tracking |
| **Filter** | `receiver=request.user` | `sender=request.user` |

## Notes

- This endpoint returns all sent messages for the authenticated user
- Messages are returned in database order (typically newest first)
- The `read` field indicates whether the recipient has read the message
- Empty arrays are returned when no messages are found
- All timestamps are in ISO 8601 format
- Message content is limited to 4096 characters
- This endpoint is optimized for sent message tracking and management
- Consider implementing pagination for users with many sent messages
- The endpoint provides a foundation for building comprehensive message management interfaces
- Use this endpoint in conjunction with Get Messages for complete message management
