# WhiteFlag Crypto

The Fennel API provides comprehensive WhiteFlag protocol encryption capabilities, allowing you to send and receive encrypted WhiteFlag messages on the blockchain while maintaining privacy and security.

## Overview

WhiteFlag crypto integration enables:
- **Encrypted WhiteFlag Messages**: Send private WhiteFlag messages using shared secrets
- **APIGroup-based Privacy**: Messages are encrypted for specific recipient groups
- **Blockchain Storage**: Encrypted messages are stored on-chain but only readable by intended recipients
- **Protocol Compliance**: Full WhiteFlag protocol support with encryption

## How It Works

### Encryption Process

1. **Message Creation**: Create your WhiteFlag message
2. **Recipient Specification**: Specify the `recipient_group` parameter
3. **Key Negotiation**: API automatically generates shared symmetric encryption key
4. **Message Encryption**: Message is encrypted using the shared key
5. **Blockchain Storage**: Encrypted message is stored on-chain

### Decryption Process

1. **Message Retrieval**: Retrieve encrypted message from blockchain
2. **Sender Identification**: Specify the `sender_group` parameter
3. **Key Negotiation**: API generates the same shared symmetric encryption key
4. **Message Decryption**: Message is decrypted and returned in plaintext

## API Endpoints

### Core WhiteFlag Crypto Endpoints

- **[Encrypt WhiteFlag Message](Encrypt-Message)**: Encrypt WhiteFlag messages for specific recipients
- **[Decrypt WhiteFlag Message](Decrypt-Message)**: Decrypt WhiteFlag messages from specific senders
- **[Check WhiteFlag Encryption](Is-This-Encrypted)**: Verify if a message is encrypted

### Integration with WhiteFlag Protocol

The crypto endpoints work seamlessly with standard WhiteFlag endpoints:

- **`/v1/whiteflag/encode/`**: Add `recipient_group` parameter for encryption
- **`/v1/whiteflag/decode/`**: Add `sender_group` parameter for decryption
- **`/v1/whiteflag/encode_list/`**: Batch encoding with encryption support
- **`/v1/whiteflag/decode_list/`**: Batch decoding with decryption support
- **`/v1/whiteflag/send_signal_with_annotations/`**: Send encrypted signals with annotations

## Key Management

### APIGroup Keypairs

- **Automatic Generation**: Keypairs are generated when you create an APIGroup
- **Dashboard Management**: Manage keys through the [Fennel Dashboard](https://api.fennellabs.com/dashboard/)
- **Public Key Visibility**: Only public keys are visible in the dashboard
- **Private Key Security**: Private keys are securely stored and managed by the API

### Shared Secret Generation

- **Automatic Process**: Shared secrets are generated automatically during encryption/decryption
- **Recipient-based**: Each recipient group gets a unique shared secret
- **Symmetric Encryption**: Uses AES encryption with the shared secret
- **Key Derivation**: Based on Diffie-Hellman key exchange between APIGroups

## Usage Examples

### Sending Encrypted WhiteFlag Messages

```http
POST /v1/whiteflag/encode/
Authorization: Token your_auth_token
Content-Type: application/json

{
    "message": "Your WhiteFlag message content",
    "recipient_group": "recipient_apigroup_id"
}
```

### Receiving and Decrypting Messages

```http
POST /v1/whiteflag/decode/
Authorization: Token your_auth_token
Content-Type: application/json

{
    "message": "encrypted_whiteflag_message",
    "sender_group": "sender_apigroup_id"
}
```

## Security Features

### Privacy Protection

- **Message Isolation**: Only intended recipients can decrypt messages
- **APIGroup Isolation**: Messages are encrypted per recipient group
- **Blockchain Privacy**: Encrypted messages on-chain are unreadable without proper keys
- **Access Control**: API enforces recipient-based access restrictions

### Key Security

- **Secure Storage**: Private keys are stored securely in the database
- **Key Rotation**: Support for key rotation and management
- **Access Logging**: All key operations are logged for security auditing
- **Token Authentication**: All endpoints require valid authentication tokens

## Best Practices

### Message Security

- **Verify Recipients**: Always verify recipient APIGroup IDs before sending
- **Key Management**: Regularly rotate APIGroup keypairs for enhanced security
- **Message Validation**: Validate message content before encryption
- **Error Handling**: Implement proper error handling for encryption/decryption failures

### Integration Guidelines

- **Consistent Grouping**: Use consistent APIGroup management across your application
- **Token Management**: Ensure valid authentication tokens for all crypto operations
- **Message Format**: Follow WhiteFlag protocol standards for message formatting
- **Testing**: Test encryption/decryption flows thoroughly before production use

## Error Handling

### Common Scenarios

- **Invalid Recipient**: Recipient APIGroup doesn't exist or is inaccessible
- **Missing Keys**: Sender or recipient doesn't have valid keypairs
- **Authentication Failure**: Invalid or expired authentication tokens
- **Message Format**: Invalid WhiteFlag message format

### Troubleshooting

- **Check APIGroup Status**: Verify both sender and recipient APIGroups are active
- **Validate Keys**: Ensure both parties have generated keypairs
- **Token Verification**: Confirm authentication tokens are valid and not expired
- **Message Format**: Verify WhiteFlag message follows protocol standards

## Integration Notes

### Database Operations

The WhiteFlag crypto system performs these key database operations:
- **Keypair Lookup**: Retrieves APIGroup keypairs for encryption/decryption
- **Shared Secret Generation**: Creates symmetric keys from keypairs
- **Message Storage**: Stores encrypted messages with access restrictions
- **Access Control**: Enforces recipient-based message visibility

### Performance Considerations

- **Key Caching**: Frequently accessed keypairs are cached for performance
- **Batch Operations**: Use batch endpoints for multiple message operations
- **Response Optimization**: Encrypted messages are optimized for blockchain storage
- **Database Indexing**: Proper indexing ensures fast key and message retrieval

## Related Documentation

- **[Diffie-Hellman Overview](../Diffie-Hellman)**: Understanding the underlying crypto protocol
- **[Get My Keypair](../Get-My-Keypair)**: Managing your APIGroup keypairs
- **[Generate Keypair](../Generate-Keypair)**: Creating new keypairs
- **[Additional Information](../../AdditionalINFO)**: Complete crypto system overview
- **[API Examples](https://github.com/fennellabs/fennel-deploy/blob/main/fennel-service-api/requests/api.http)**: Working code examples

## Notes

- WhiteFlag crypto integration requires valid APIGroup keypairs for both sender and recipient
- Messages are encrypted using industry-standard AES encryption with shared secrets
- The system maintains full WhiteFlag protocol compliance while adding privacy features
- All crypto operations are logged for security and compliance purposes
- Consider implementing key rotation policies for enhanced security
- The encryption system is designed to scale with your application's needs