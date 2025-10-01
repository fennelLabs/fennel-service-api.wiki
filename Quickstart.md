# Quickstart Guide

Welcome to the Fennel Network API! This guide will help you get started with secure, trusted communication channels for exchanging sensitive or mission-critical information.

## Overview

Fennel Network provides:
- **Secure Authentication** - Token-based authentication system
- **Blockchain Integration** - Direct interaction with Fennel's blockchain
- **WhiteFlag Protocol** - Humanitarian communication standards
- **Group Management** - Multi-user organization capabilities
- **End-to-End Encryption** - Secure message exchange

## Getting Started

### 1. Authentication

First, you'll need to create an account and get an authentication token.

#### Register a New Account
```bash
curl -X POST https://fennel.network/api/v1/auth/register/ \
  -H "Content-Type: application/json" \
  -d '{
    "username": "your_username",
    "email": "your_email@example.com",
    "password": "your_secure_password"
  }'
```

**Response:**
```json
{
  "user": {
    "id": 18,
    "username": "your_username",
    "email": "your_email@example.com",
    "keys": null
  },
  "token": "adbaa6b22f0db96e4a53db15ab7227812831641509aada4e1ca4e159f0c74a58"
}
```

#### Login (if you already have an account)
```bash
curl -X POST https://fennel.network/api/v1/auth/login/ \
  -H "Content-Type: application/json" \
  -d '{
    "username": "your_username",
    "password": "your_password"
  }'
```

**Save your token** - you'll need it for all subsequent API requests:
```
Authorization: Token your_auth_token_here
```

### 2. Blockchain Account Setup

To interact with Fennel's blockchain, you need to create a blockchain account.

#### Create Blockchain Account
```bash
curl -X POST https://fennel.network/api/v1/fennel/create_account/ \
  -H "Authorization: Token your_auth_token_here"
```

#### Get Your Blockchain Address
```bash
curl -X GET https://fennel.network/api/v1/fennel/get_address/ \
  -H "Authorization: Token your_auth_token_here"
```

#### Check Your Balance
```bash
curl -X GET https://fennel.network/api/v1/fennel/get_account_balance/ \
  -H "Authorization: Token your_auth_token_here"
```

### 3. WhiteFlag Communication

WhiteFlag is the first communication protocol supported by Fennel Network, designed for humanitarian communications.

#### Generate Shared Token
```bash
curl -X POST https://fennel.network/api/v1/whiteflag/generate_shared_token/ \
  -H "Authorization: Token your_auth_token_here"
```

#### Generate Public Token
```bash
curl -X POST https://fennel.network/api/v1/whiteflag/generate_public_token/ \
  -H "Authorization: Token your_auth_token_here" \
  -H "Content-Type: application/json" \
  -d '{
    "shared_token": "your_shared_token",
    "address": "your_blockchain_address"
  }'
```

#### Authenticate on WhiteFlag Network
```bash
curl -X POST https://fennel.network/api/v1/whiteflag/authenticate/ \
  -H "Authorization: Token your_auth_token_here" \
  -H "Content-Type: application/json" \
  -d '{
    "verificationData": "your_verification_data"
  }'
```

### 4. Sending Messages

#### Encode a WhiteFlag Message
```bash
curl -X POST https://fennel.network/api/v1/whiteflag/encode/ \
  -H "Authorization: Token your_auth_token_here" \
  -H "Content-Type: application/json" \
  -d '{
    "messageType": "001",
    "referenceIndicator": "0",
    "referencedMessage": "",
    "subjectCode": "00",
    "subjectText": "Test Message",
    "objectType": "00",
    "objectText": "Hello from Fennel Network"
  }'
```

#### Get Transaction Fee
```bash
curl -X POST https://fennel.network/api/v1/fennel/get_fee_for_new_signal/ \
  -H "Authorization: Token your_auth_token_here" \
  -H "Content-Type: application/json" \
  -d '{
    "content": "your_encoded_whiteflag_message"
  }'
```

**Note:** Fees serve as rate limiters and pay for compute time on the blockchain. If your balance doesn't cover the fee, you can still submit the signal to the network, but it won't be synced to the blockchain for public consumption.

#### Send Signal to Blockchain
```bash
curl -X POST https://fennel.network/api/v1/fennel/send_new_signal/ \
  -H "Authorization: Token your_auth_token_here" \
  -H "Content-Type: application/json" \
  -d '{
    "content": "your_encoded_whiteflag_message"
  }'
```

### 5. Receiving Messages

#### Get Signal History
```bash
curl -X GET https://fennel.network/api/v1/fennel/get_signals/ \
  -H "Authorization: Token your_auth_token_here"
```

#### Get Unsynced Signals
```bash
curl -X GET https://fennel.network/api/v1/fennel/get_unsynced_signals/ \
  -H "Authorization: Token your_auth_token_here"
```

#### Sync Signal to Blockchain
```bash
curl -X POST https://fennel.network/api/v1/fennel/sync_signal/ \
  -H "Authorization: Token your_auth_token_here" \
  -H "Content-Type: application/json" \
  -d '{
    "signal_id": "your_signal_id"
  }'
```

#### Confirm Signal (Let sender know you received it)
```bash
curl -X POST https://fennel.network/api/v1/fennel/confirm_signal/ \
  -H "Authorization: Token your_auth_token_here" \
  -H "Content-Type: application/json" \
  -d '{
    "signal_id": "signal_id_to_confirm"
  }'
```

#### Decode a WhiteFlag Message
```bash
curl -X POST https://fennel.network/api/v1/whiteflag/decode/ \
  -H "Authorization: Token your_auth_token_here" \
  -H "Content-Type: application/json" \
  -d '{
    "message": "hex_encoded_whiteflag_message"
  }'
```

### 6. Group Management (Optional)

For multi-user organizations, you can create and manage API groups.

#### Create a Group
```bash
curl -X POST https://fennel.network/api/v1/group/create/ \
  -H "Authorization: Token your_auth_token_here" \
  -H "Content-Type: application/json" \
  -d '{
    "api_group_name": "my_organization",
    "email": "admin@myorg.com"
  }'
```

#### Add Users to Group
```bash
curl -X POST https://fennel.network/api/v1/group/add_user/ \
  -H "Authorization: Token your_auth_token_here" \
  -H "Content-Type: application/json" \
  -d '{
    "username": "new_member",
    "api_group_name": "my_organization"
  }'
```

### 7. Encryption (Advanced)

For secure, encrypted communications:

#### Generate Keypair
```bash
curl -X POST https://fennel.network/api/v1/crypto/dh/generate_keypair/ \
  -H "Authorization: Token your_auth_token_here"
```

#### Get Shared Secret
```bash
curl -X POST https://fennel.network/api/v1/crypto/dh/get_shared_secret/ \
  -H "Authorization: Token your_auth_token_here" \
  -H "Content-Type: application/json" \
  -d '{
    "secret": "your_private_key",
    "public": "recipient_public_key"
  }'
```

#### Encrypt Message
```bash
curl -X POST https://fennel.network/api/v1/crypto/dh/dm/encrypt_message/ \
  -H "Authorization: Token your_auth_token_here" \
  -H "Content-Type: application/json" \
  -d '{
    "message": "Hello, this is a secret message!",
    "shared_secret": "your_shared_secret"
  }'
```

## Testing Network

If you're using the testing network (`https://api.fennellabs.com/v1/`), you can request test tokens by sending your blockchain address to [info@fennellabs.com](mailto:info@fennellabs.com). 

**Important:** The test network is reset periodically and is not a live monetized chain.

## Next Steps

- Explore the [API Reference](Home) for detailed endpoint documentation
- Check out [Group Management](v1/group/Group) for multi-user features
- Learn about [WhiteFlag Protocol](v1/whiteflag/Whiteflag) for humanitarian communications
- Review [Cryptography](v1/crypto/Crypto) for secure messaging

## Support

- **Documentation**: Browse the [API Reference](Home) for comprehensive guides
- **Issues**: Report problems via GitHub Issues
- **Contact**: Reach out to [info@fennellabs.com](mailto:info@fennellabs.com) for support

## Security Notes

- Always use HTTPS for API requests
- Keep your authentication tokens secure
- Store private keys safely
- Use strong passwords
- Regularly rotate your credentials

---

**Ready to build secure communications?** Start with authentication and work your way through the examples above!
