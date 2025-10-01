# Message System API

The Message System API provides comprehensive functionality for direct private messaging between users within the Fennel ecosystem. These endpoints enable secure, authenticated communication between individual users through a simple and efficient messaging system.

## Overview

The Message System endpoints allow authenticated users to:
- Send private messages to other users
- Retrieve received messages
- View sent messages
- Access specific messages by ID
- Track message read status

## Message System Architecture

The messaging system is built on a simple but effective architecture:
- **Direct User-to-User Communication**: Messages are sent directly between authenticated users
- **Database Storage**: All messages are stored in the PostgreSQL database
- **Authentication Required**: All operations require valid user authentication
- **Read Status Tracking**: Messages include read/unread status tracking
- **Timestamp Management**: Automatic timestamping for all messages

## Available Endpoints

### Message Management
- **[Get Messages](Get-Messages)** - Retrieve all messages received by the authenticated user
- **[Get Sent Messages](Get-Sent-Messages)** - Retrieve all messages sent by the authenticated user
- **[Get Message by ID](Get-Message-by-ID)** - Retrieve a specific message by its ID
- **[Send Message](Send-Message)** - Send a new private message to another user

## Authentication

All Message System endpoints require authentication.

**Authentication Type**: Token Authentication  
**Required**: Valid user token  
**User Requirements**: User must be authenticated and have a valid account

## Message Data Structure

### Message Fields
- `id` (integer): Unique message identifier
- `sender` (string): Username of the message sender
- `receiver` (string): Username of the message recipient
- `message` (string): The message content (max 4096 characters)
- `timestamp` (datetime): When the message was sent
- `read` (boolean): Whether the message has been read

### Message Constraints
- **Message Length**: Maximum 4096 characters per message
- **Receiver Validation**: Receiver must be a valid username
- **Authentication**: Only authenticated users can send/receive messages
- **User Existence**: Both sender and receiver must exist in the system

## Use Cases

### Direct Communication
- **User-to-User Messaging**: Direct communication between individual users
- **Private Conversations**: Secure messaging without public visibility
- **Real-time Communication**: Immediate message delivery and retrieval

### Message Management
- **Inbox Management**: View and organize received messages
- **Sent Message Tracking**: Keep track of messages you've sent
- **Message History**: Access complete conversation history
- **Read Status**: Track which messages have been read

### Integration Scenarios
- **Application Integration**: Integrate messaging into applications
- **Notification Systems**: Build notification systems on top of messaging
- **User Support**: Provide direct user support channels
- **Collaboration Tools**: Enable user collaboration through messaging

## Security Considerations

### Authentication & Authorization
- **Token Authentication**: All endpoints require valid authentication tokens
- **User Validation**: Only authenticated users can access messaging features
- **Message Privacy**: Messages are only accessible to sender and receiver

### Data Protection
- **Database Storage**: Messages stored securely in PostgreSQL database
- **User Isolation**: Users can only access their own messages
- **Input Validation**: All message content is validated before storage

### Privacy Features
- **Private Messaging**: Messages are not publicly visible
- **User Control**: Users control their own message data
- **Secure Transmission**: Messages transmitted over HTTPS

## Integration Notes

### Database Schema
The messaging system uses the `PrivateMessage` model with the following structure:
- **Foreign Keys**: Links to User model for sender and receiver
- **Message Content**: Text field with 4096 character limit
- **Timestamps**: Automatic timestamping for message creation
- **Read Status**: Boolean field for tracking read status

### API Response Format
All endpoints return JSON responses with consistent formatting:
- **Success Responses**: Include relevant data in structured format
- **Error Responses**: Provide clear error messages and status codes
- **Authentication Errors**: Return 401 for invalid authentication
- **Validation Errors**: Return 400 for invalid input data

### Performance Considerations
- **Database Queries**: Optimized queries for message retrieval
- **Pagination**: Consider implementing pagination for large message lists
- **Caching**: Message data can be cached for improved performance
- **Indexing**: Database indexes on user and timestamp fields

## Best Practices

### Message Sending
- **Validate Recipients**: Ensure recipient usernames are valid before sending
- **Content Validation**: Validate message content before transmission
- **Error Handling**: Implement proper error handling for failed sends
- **User Feedback**: Provide clear feedback for successful/failed operations

### Message Retrieval
- **Efficient Queries**: Use efficient database queries for message retrieval
- **Pagination**: Implement pagination for large message lists
- **Caching**: Cache frequently accessed messages
- **Real-time Updates**: Consider WebSocket integration for real-time updates

### Security
- **Input Sanitization**: Sanitize all user input before processing
- **Authentication**: Always validate authentication tokens
- **Rate Limiting**: Implement rate limiting to prevent abuse
- **Audit Logging**: Log message operations for security auditing

## Dependencies

### Required Services
- **Database**: PostgreSQL database for message storage
- **Authentication System**: User authentication and token validation
- **User Management**: User account management system

### External Dependencies
- **Django Framework**: Web framework for API implementation
- **Django REST Framework**: API framework for endpoint implementation
- **Knox Authentication**: Token-based authentication system

## Notes

- The Message System provides a foundation for user-to-user communication
- Messages are stored permanently in the database until manually deleted
- The system supports both read and unread message tracking
- All message operations require valid user authentication
- Message content is limited to 4096 characters per message
- The system is designed for direct user communication, not group messaging
- Integration with other Fennel services enables enhanced messaging capabilities
- Consider implementing message encryption for enhanced privacy
- The system provides a solid foundation for building chat applications
