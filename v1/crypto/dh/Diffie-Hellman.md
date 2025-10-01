# Diffie-Hellman Cryptography

The Fennel API provides comprehensive Diffie-Hellman key exchange and symmetric encryption capabilities for secure communication between users and WhiteFlag message encryption.

## Overview

The Diffie-Hellman implementation allows users to:
- Generate keypairs for secure communication
- Exchange public keys safely
- Create shared secrets for symmetric encryption
- Encrypt and decrypt both regular messages and WhiteFlag protocol messages

## Available Endpoints

### Key Management
- **[Generate Keypair](Generate-Keypair)** - Create a new DH keypair for your account
- **[Get My Keypair](Get-My-Keypair)** - Retrieve your existing DH keypair
- **[Get Public Key By Username](Get-Public-Key-By-Username)** - Retrieve another user's public key by username
- **[Get Public Key By Address](Get-Public-Key-By-Address)** - Retrieve another user's public key by blockchain address
- **[Get Shared Secret](Get-Shared-Secret)** - Generate a shared secret for symmetric encryption

### Direct Message Encryption
- **[Encrypt Direct Message](Encrypt-Direct-Message)** - Encrypt direct messages using shared secrets
- **[Decrypt Direct Message](Decrypt-Direct-Message)** - Decrypt direct messages using shared secrets

### WhiteFlag Message Encryption
- **[Encrypt Message](Encrypt-Message)** - Encrypt a WhiteFlag message
- **[Decrypt Message](Decrypt-Message)** - Decrypt a WhiteFlag message
- **[Is This Encrypted](Is-This-Encrypted)** - Check if a WhiteFlag message is encrypted

## Authentication

All Diffie-Hellman endpoints require authentication using Knox token authentication:

```
Authorization: Token your_auth_token_here
```

## Usage Flow

### 1. Generate Your Keypair
```bash
curl -X POST https://fennel.network/api/v1/crypto/dh/generate_keypair/ \
  -H "Authorization: Token your_token"
```

### 2. Get Another User's Public Key
```bash
curl -X POST https://fennel.network/api/v1/crypto/dh/get_public_key_by_username/ \
  -H "Authorization: Token your_token" \
  -d '{"username": "target_user"}'
```

### 3. Generate Shared Secret
```bash
curl -X POST https://fennel.network/api/v1/crypto/dh/get_shared_secret/ \
  -H "Authorization: Token your_token" \
  -d '{"secret": "your_private_key", "public": "their_public_key"}'
```

### 4. Encrypt/Decrypt Messages
```bash
curl -X POST https://fennel.network/api/v1/crypto/dh/whiteflag/encrypt_message/ \
  -H "Authorization: Token your_token" \
  -d '{"message": "WF1A00...", "shared_secret": "shared_secret"}'
```

## Security Notes

- Private keys are securely stored in the database and never exposed in API responses
- Public keys can be safely shared and are needed for establishing encrypted communication
- Shared secrets should be used immediately and not stored long-term
- All cryptographic operations are performed by the secure Fennel CLI service
- Each user can only have one active keypair at a time

## Dependencies

The crypto endpoints rely on:
- **Knox Authentication**: For secure API access
- **Fennel CLI Service**: For cryptographic operations
- **PostgreSQL Database**: For secure key storage

## Related Documentation

- **[WhiteFlag Overview](WhiteflagOverview)** - Comprehensive guide to WhiteFlag protocol integration
- **[Crypto API Endpoints](../Crypto)** - Complete list of all crypto endpoints
- **[Additional Information](../AdditionalINFO)** - Detailed crypto system architecture