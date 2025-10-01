# Crypto API

The Crypto API provides comprehensive cryptographic functionality for secure communication within the Fennel ecosystem. These endpoints enable Diffie-Hellman key exchange, message encryption/decryption, and secure key management for direct messaging and WhiteFlag protocol integration.

## Overview

The Crypto API endpoints allow authenticated users to:
- Generate and retrieve Diffie-Hellman keypairs
- Encrypt and decrypt direct messages using shared secrets
- Integrate with WhiteFlag protocol for encrypted communications
- Manage cryptographic keys securely

## Crypto System Architecture

The cryptographic system is built on industry-standard protocols:
- **Diffie-Hellman Key Exchange**: Secure key agreement between parties
- **Shared Secret Generation**: Derive encryption keys from keypairs
- **Message Encryption/Decryption**: AES-based encryption for secure messaging
- **Key Management**: Secure storage and retrieval of cryptographic keys
- **WhiteFlag Integration**: Protocol-compliant encryption for WhiteFlag messages

## Available Endpoints

### Key Management
- **[Get My Keypair](dh/Get-My-Keypair)** - Retrieve the authenticated user's Diffie-Hellman keypair
- **[Generate Keypair](dh/Generate-Keypair)** - Generate a new Diffie-Hellman keypair
- **[Get Shared Secret](dh/Get-Shared-Secret)** - Generate shared secret from keypairs

### Direct Message Encryption
- **[Encrypt Direct Message](dh/dm/Encrypt-Direct-Message)** - Encrypt any message using shared secret (general-purpose)
- **[Decrypt Direct Message](dh/dm/Decrypt-Direct-Message)** - Decrypt any message using shared secret (general-purpose)

### WhiteFlag Integration
- **[Encrypt WhiteFlag Message](dh/whiteflag/Encrypt-Message)** - Encrypt WhiteFlag protocol messages
- **[Decrypt WhiteFlag Message](dh/whiteflag/Decrypt-Message)** - Decrypt WhiteFlag protocol messages
- **[Check WhiteFlag Encryption](dh/whiteflag/Is-This-Encrypted)** - Check if WhiteFlag message is encrypted

### Public Key Discovery
- **[Get Public Key by Username](dh/Get-Public-Key-By-Username)** - Retrieve public key by username
- **[Get Public Key by Address](dh/Get-Public-Key-By-Address)** - Retrieve public key by blockchain address

## Complete Endpoint Reference

All crypto endpoints are available under the `/v1/crypto/` base path:

### Key Management Endpoints
- `POST /v1/crypto/dh/generate_keypair/` - Generate new Diffie-Hellman keypair
- `POST /v1/crypto/dh/get_my_keypair/` - Retrieve authenticated user's keypair
- `POST /v1/crypto/dh/get_shared_secret/` - Generate shared secret from keypairs

### Public Key Discovery Endpoints
- `POST /v1/crypto/dh/get_public_key_by_username/` - Get public key by username
- `POST /v1/crypto/dh/get_public_key_by_address/` - Get public key by blockchain address

### Direct Message Encryption Endpoints
- `POST /v1/crypto/dh/dm/encrypt_message/` - Encrypt any message using shared secret
- `POST /v1/crypto/dh/dm/decrypt_message/` - Decrypt any message using shared secret

### WhiteFlag Protocol Endpoints
- `POST /v1/crypto/dh/whiteflag/encrypt_message/` - Encrypt WhiteFlag protocol messages
- `POST /v1/crypto/dh/whiteflag/decrypt_message/` - Decrypt WhiteFlag protocol messages
- `POST /v1/crypto/dh/whiteflag/is_this_encrypted/` - Check if WhiteFlag message is encrypted

## Authentication

All Crypto API endpoints require authentication.

**Authentication Type**: Token Authentication  
**Required**: Valid user token  
**User Requirements**: User must be authenticated and have a valid account

## Cryptographic Concepts

### Diffie-Hellman Key Exchange
- **Purpose**: Secure key agreement between two parties
- **Algorithm**: Elliptic Curve Diffie-Hellman (ECDH)
- **Security**: Provides perfect forward secrecy
- **Usage**: Generate shared secrets for message encryption

### Shared Secret Generation
- **Process**: Combine private key with partner's public key
- **Output**: Symmetric encryption key
- **Usage**: Encrypt/decrypt messages between parties
- **Security**: Only parties with matching keypairs can derive the same secret

### Message Encryption
- **Algorithm**: AES (Advanced Encryption Standard)
- **Mode**: Symmetric encryption using shared secrets
- **Purpose**: Secure direct messaging between users
- **Integration**: Works with both direct messages and WhiteFlag protocol

## Use Cases

### Direct Messaging
- **Secure Communication**: Encrypt private messages between users
- **Key Exchange**: Establish secure communication channels
- **Message Privacy**: Ensure message content remains confidential
- **Forward Secrecy**: Generate new keys for each conversation

### WhiteFlag Protocol Integration
- **Protocol Compliance**: Encrypt WhiteFlag messages according to standard
- **Signal Encryption**: Secure WhiteFlag signals on the blockchain
- **Authentication**: Verify message authenticity and integrity
- **Confidentiality**: Protect sensitive WhiteFlag communications

### Key Management
- **Key Generation**: Create new cryptographic keypairs
- **Key Storage**: Securely store and retrieve user keys
- **Key Discovery**: Find public keys by username or address
- **Key Rotation**: Generate new keys for enhanced security

## Security Considerations

### Authentication & Authorization
- **Token Authentication**: All endpoints require valid authentication tokens
- **User Validation**: Only authenticated users can access crypto features
- **Key Privacy**: Private keys are only accessible to the key owner

### Data Protection
- **Secure Storage**: Keys stored securely in PostgreSQL database
- **Encrypted Transmission**: All communication over HTTPS
- **Input Validation**: All cryptographic inputs are validated
- **Error Handling**: Secure error responses without information leakage

### Cryptographic Security
- **Strong Algorithms**: Uses industry-standard cryptographic algorithms
- **Key Management**: Proper key generation, storage, and disposal
- **Perfect Forward Secrecy**: New keys for each communication session
- **Side-Channel Protection**: Secure implementation of cryptographic operations

## Integration Notes

### Database Schema
The crypto system uses the `UserKeys` model with the following structure:
- **User Association**: Links keys to specific users
- **Public Key Storage**: Stores Diffie-Hellman public keys
- **Private Key Storage**: Stores Diffie-Hellman private keys
- **Key Management**: Supports key generation and retrieval

### Fennel CLI Integration
The crypto system integrates with the Fennel CLI service for:
- **Key Generation**: Generate new Diffie-Hellman keypairs
- **Shared Secret Derivation**: Compute shared secrets from keypairs
- **Message Encryption/Decryption**: Perform cryptographic operations
- **WhiteFlag Operations**: Protocol-compliant encryption/decryption

### API Response Format
All endpoints return JSON responses with consistent formatting:
- **Success Responses**: Include relevant cryptographic data
- **Error Responses**: Provide clear error messages and status codes
- **Authentication Errors**: Return 401 for invalid authentication
- **Validation Errors**: Return 400 for invalid input data

## Performance Considerations

### Cryptographic Operations
- **Key Generation**: Optimized for fast keypair creation
- **Encryption/Decryption**: Efficient AES operations
- **Shared Secret Derivation**: Fast ECDH computations
- **Database Queries**: Optimized key retrieval operations

### Caching Strategy
- **Key Caching**: Cache frequently accessed public keys
- **Shared Secret Caching**: Cache computed shared secrets
- **Response Caching**: Cache encrypted/decrypted messages when appropriate

## Best Practices

### Key Management
- **Regular Key Rotation**: Generate new keys periodically
- **Secure Key Storage**: Protect private keys from unauthorized access
- **Key Backup**: Implement secure key backup strategies
- **Key Recovery**: Provide secure key recovery mechanisms

### Message Encryption
- **Unique Shared Secrets**: Use different secrets for different conversations
- **Message Authentication**: Verify message integrity and authenticity
- **Error Handling**: Handle encryption/decryption failures gracefully
- **Performance Optimization**: Optimize for high-volume messaging

### Security Implementation
- **Input Validation**: Validate all cryptographic inputs
- **Error Handling**: Provide secure error responses
- **Audit Logging**: Log cryptographic operations for security auditing
- **Rate Limiting**: Implement rate limiting to prevent abuse

## Dependencies

### Required Services
- **Database**: PostgreSQL database for key storage
- **Fennel CLI**: Cryptographic operations service
- **Authentication System**: User authentication and token validation
- **User Management**: User account management system

### External Dependencies
- **Django Framework**: Web framework for API implementation
- **Django REST Framework**: API framework for endpoint implementation
- **Knox Authentication**: Token-based authentication system
- **Requests Library**: HTTP client for Fennel CLI communication

## Notes

- The Crypto API provides a foundation for secure communication in the Fennel ecosystem
- All cryptographic operations use industry-standard algorithms and protocols
- The system integrates seamlessly with WhiteFlag protocol for blockchain messaging
- Keys are stored securely and only accessible to authenticated users
- The API supports both direct messaging and WhiteFlag protocol encryption
- Consider implementing key rotation policies for enhanced security
- The system provides perfect forward secrecy for secure communications
- Integration with Fennel CLI ensures high-performance cryptographic operations


## Additional Information

The Fennel API supports Diffie-Hellman-based symmetric key encryption.

# Internal Key Management Functions

The API currently controls visibility of WhiteFlag messages through the use of APIGroup-specific keypairs. When you create an APIGroup through our dashboard at [https://api.fennellabs.com/dashboard/](https://api.fennellabs.com/dashboard/), you'll see a field at the top of the page listing "Public Key: None". Click on this to generate a keypair - only the public key is visible. The private key is locked to the database, or specific API calls which will be used for external key management in the future.

These keys will automatically be used to generate a shared symmetric encryption key any time a message is sent to your APIGroup.

Any time you want to send a private message to another APIGroup (or your own), you'll specify a recipient group in your request (see [requests/api.http](https://github.com/fennellabs/fennel-deploy/blob/main/fennel-service-api/requests/api.http) for examples of how to do this for different requests). The API will automatically generate a shared symmetric encryption key for the recipient group, encrypt the message with that key, and place a limitation on the API's copy of the message so that only the recipient will be able to see it in their received messages when calling the `get_signals` endpoint. The encrypted message itself will be committed to the chain, meaning that they'll only be retrievable through the below decode/decrypt endpoint if you are a member of the recipient group.

# WhiteFlag Crypto

## Encryption

Encryption is now available for all encoding functions. Simply call the `/v1/whiteflag/encode/` endpoint with the optional `recipient_group` parameter, which will inform the API which API group the message is intended for. It will use this information to negotiate the proper shared symmetric encryption key, and encrypt the message before returning it to you. You can then send the encrypted message to the API, and it will be stored on the chain in an encrypted state. The recipient group will be able to decrypt the message using the `/v1/whiteflag/decode/` endpoint.

Check out the [requests/api.http](https://github.com/fennellabs/fennel-deploy/blob/main/fennel-service-api/requests/api.http) file for examples of how to use this endpoint.

## Decryption

Anywhere you're decoding a WhiteFlag message, you can now optionally decrypt it as well. This is done by calling the `/v1/whiteflag/decode/` endpoint with the optional `sender_group` parameter, which will inform the API which API group the message was sent by. It will use this information to negotiate the proper shared symmetric encryption key, and decrypt the message before returning it to you.

Check out the [requests/api.http](https://github.com/fennellabs/fennel-deploy/blob/main/fennel-service-api/requests/api.http) file for examples of how to use this endpoint.

# Compound Endpoints

The API has a handful of more complex endpoints that carry out several WhiteFlag operations at once, and also support privacy functionality. As above, any time you're encoding a WhiteFlag message, you can optionally encrypt it as well. Any time you're decoding a WhiteFlag message, you can optionally decrypt it. These endpoints are:

* `/v1/whiteflag/encode_list/`
* `/v1/whiteflag/decode_list/`
* `/v1/whiteflag/send_signal_with_annotations/`

Check out the [requests/api.http](https://github.com/fennellabs/fennel-deploy/blob/main/fennel-service-api/requests/api.http) file for examples of how to use these endpoints.

The `/v1/fennel/send_new_signal/` endpoint also supports an optional `recipient_group` parameter, which will inform the API which API group should be able to retrieve that message from the API. This does not encrypt the message, and as such is intended to be used in conjunction with other views to send an already-encrypted message.

# NOTE

There are also other endpoints for encryption and decryption which will give you different levels of control over what happens to the message, but are intended for lower-level access to the cryptography process. These are documented in the API reference as well.