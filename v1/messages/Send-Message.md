# Send Message

```HTTP
POST /v1/messages/send_message/
```

Sends a new private message to another user. This endpoint allows authenticated users to send direct messages to other users in the system, with automatic timestamping and read status tracking.

## Authentication

This endpoint requires authentication.

**Authentication Type**: Token Authentication  
**Required**: Valid user token  
**User Requirements**: User must be authenticated and have a valid account

## Request Body

```json
{
    "receiver": "alice",
    "message": "Hello, how are you doing?"
}
```

**Request Fields:**
- `receiver` (string, required): Username of the message recipient
- `message` (string, required): The message content (max 4096 characters)

### Field Constraints
- **Receiver**: Must be a valid username that exists in the system
- **Message**: Maximum 4096 characters, cannot be empty
- **Authentication**: Sender is automatically determined from the authentication token

## Response

### Success Response (200 OK)

```json
{
    "success": "message sent"
}
```

**Response Fields:**
- `success` (string): Confirmation message indicating successful message delivery

### Error Response (400 Bad Request)

```json
{
    "error": [
        [
            "receiver",
            ["This field is required."]
        ],
        [
            "message",
            ["This field is required."]
        ]
    ]
}
```

**Error Conditions:**
- Missing required fields (receiver or message)
- Invalid field values
- Message content exceeds maximum length
- Receiver username is invalid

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
    "error": "Receiver not found"
}
```

**Error Conditions:**
- Receiver username does not exist in the system
- Receiver account has been deleted or disabled

## Example Usage

### Send a Simple Message

```bash
curl -X POST https://fennel.network/api/v1/messages/send_message/ \
  -H "Authorization: Token your_auth_token_here" \
  -H "Content-Type: application/json" \
  -d '{
    "receiver": "alice",
    "message": "Hello, how are you doing?"
  }'
```

### Success Response Example

```json
{
    "success": "message sent"
}
```

### Error Response Example

```json
{
    "error": [
        [
            "receiver",
            ["This field is required."]
        ]
    ]
}
```

## Processing Flow

1. **Authentication Validation**: Verifies the provided authentication token
2. **User Identification**: Identifies the authenticated user as the sender
3. **Request Validation**: Validates the request body and required fields
4. **Receiver Validation**: Verifies the receiver username exists in the system
5. **Message Creation**: Creates a new PrivateMessage record in the database
6. **Response**: Returns success confirmation or error details

## Message Creation Process

### Database Record Creation
The endpoint creates a new `PrivateMessage` record with:
- **Sender**: Automatically set to the authenticated user
- **Receiver**: Set to the user specified in the request
- **Message**: The message content from the request
- **Timestamp**: Automatically set to current time
- **Read Status**: Automatically set to `false` (unread)

### Validation Steps
1. **Form Validation**: Uses `PrivateMessageForm` for input validation
2. **Field Validation**: Ensures all required fields are present
3. **Length Validation**: Validates message length constraints
4. **User Validation**: Verifies receiver exists in the system

## Use Cases

### Direct Communication
- Send private messages to other users
- Initiate conversations with specific users
- Send notifications or alerts to users
- Communicate important information privately

### Message Management
- Send follow-up messages in conversations
- Send reminders or updates to users
- Send system notifications to users
- Send user-to-user communications

### Application Integration
- Build messaging functionality in applications
- Implement user notification systems
- Create chat application features
- Develop communication tools

## Error Handling

### Common Error Scenarios

#### Missing Required Fields
```json
{
    "error": [
        [
            "receiver",
            ["This field is required."]
        ],
        [
            "message",
            ["This field is required."]
        ]
    ]
}
```
**Resolution**: Provide all required fields in the request body

#### Invalid Authentication Token
```json
{
    "detail": "Invalid token."
}
```
**Resolution**: Provide a valid authentication token

#### Receiver Not Found
```json
{
    "error": "Receiver not found"
}
```
**Resolution**: Verify the receiver username exists and is valid

#### Message Too Long
```json
{
    "error": [
        [
            "message",
            ["Ensure this value has at most 4096 characters (it has 5000)."]
        ]
    ]
}
```
**Resolution**: Reduce message length to 4096 characters or less

## Integration Notes

### Form Validation
The endpoint uses `PrivateMessageForm` for validation:
```python
form = PrivateMessageForm(request.data)
if not form.is_valid():
    return Response({"error": form.errors.items()})
```

### Database Operation
The endpoint creates a new message record:
```python
PrivateMessage.objects.create(
    sender=request.user,
    receiver=User.objects.get(username=form.cleaned_data["receiver"]),
    message=form.cleaned_data["message"],
)
```

### Response Format
- **Success**: Returns simple success confirmation
- **Errors**: Returns detailed error information for validation failures
- **Consistent Structure**: Error responses follow consistent format

## Security Considerations

### Authentication & Authorization
- **Token Authentication**: All requests must include valid authentication
- **User Validation**: Sender is automatically determined from authentication
- **Access Control**: Users can only send messages as themselves

### Input Validation
- **Field Validation**: All input fields are validated before processing
- **Length Limits**: Message content is limited to 4096 characters
- **User Validation**: Receiver usernames are validated before message creation

### Data Protection
- **Secure Transmission**: All communication over HTTPS
- **Input Sanitization**: All input is validated and sanitized
- **Database Security**: Messages are stored securely in the database

## Best Practices

### Client Implementation
- **Error Handling**: Implement comprehensive error handling for all scenarios
- **Input Validation**: Validate input on the client side before sending
- **User Feedback**: Provide clear feedback for successful and failed operations
- **Loading States**: Show loading states while sending messages

### Message Content
- **Length Management**: Keep messages within the 4096 character limit
- **Content Validation**: Validate message content before sending
- **User Experience**: Provide character count indicators
- **Error Prevention**: Prevent sending empty or invalid messages

### Performance Optimization
- **Efficient Queries**: Use efficient database queries for user validation
- **Caching**: Cache user information for improved performance
- **Rate Limiting**: Implement rate limiting to prevent abuse
- **Background Processing**: Consider background processing for large volumes

## Comparison with Other Endpoints

| **Aspect** | **Send Message** | **Get Messages** | **Get Sent Messages** |
|------------|------------------|------------------|----------------------|
| **Method** | POST | GET | GET |
| **Purpose** | Send new message | Retrieve received messages | Retrieve sent messages |
| **Request Body** | Required | None | None |
| **Response** | Success confirmation | Array of messages | Array of messages |
| **Authentication** | Required | Required | Required |

## Notes

- This endpoint creates new messages in the system
- The sender is automatically determined from the authentication token
- Messages are limited to 4096 characters
- The receiver must be a valid username in the system
- Messages are automatically timestamped when created
- Read status is automatically set to `false` (unread)
- This endpoint is optimized for creating new messages
- Consider implementing rate limiting to prevent message spam
- The endpoint provides a foundation for building messaging systems
- Use this endpoint in conjunction with retrieval endpoints for complete message management
