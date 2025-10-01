# WhiteFlag Protocol API

The WhiteFlag API provides comprehensive support for the WhiteFlag protocol - a digital messaging standard for humanitarian and emergency communications. These endpoints handle message encoding, decoding, authentication, and cryptographic operations.

## Overview

The WhiteFlag endpoints allow users to:
- Encode and decode WhiteFlag protocol messages
- Authenticate and discontinue authentication
- Generate shared and public tokens for cryptographic operations
- Send and manage WhiteFlag signals on the blockchain
- Handle batch operations for multiple signals
- Manage message annotations and references

## WhiteFlag Protocol

WhiteFlag is an open standard for digital humanitarian communications that enables:
- **Standardized Messaging**: Structured format for emergency and humanitarian messages
- **Authentication**: Cryptographic verification of message senders
- **Encryption**: Secure communication between parties
- **Referencing**: Link messages to create conversation threads
- **Discontinuation**: Ability to retract or update previous messages

## Available Endpoints

### Core Protocol Operations
- **[Healthcheck](healthcheck)** - Check WhiteFlag CLI service connectivity
- **[Encode](encode)** - Encode WhiteFlag protocol messages
- **[Decode](decode)** - Decode WhiteFlag protocol messages
- **[Authenticate](authenticate)** - Create WhiteFlag authentication messages
- **[Discontinue Authentication](Discontinue-Authentication)** - Discontinue previous authentication

### Token & Cryptography
- **[Generate Shared Token](Generate-Shared-Token)** - Generate UUID for shared operations
- **[Generate Public Token](Generate-Public-Token)** - Generate public verification tokens
- **[Generate Encryption Key](Generate-Encryption-Key)** - Generate shared encryption key between API groups

### Compound Operations
- **[Encode List](Encode-List)** - Encode multiple WhiteFlag messages
- **[Decode List](Decode-List)** - Decode multiple WhiteFlag messages
- **[Encode And Send Signal](Encode-And-Send-Signal)** - Encode and send to blockchain
- **[Send Signal With Annotations](Send-Signal-With-Annotations)** - Send with metadata annotations

### Signal Management
- **[Discontinue Signal](Discontinue-Signal)** - Retract/discontinue previous signals
- **[Get Fee For Discontinue Signal](Get-Fee-For-Discontinue-Signal)** - Calculate discontinuation fees

### Fee Calculation
- **[Get Fee For Encode And Send Signal](Get-Fee-For-Encode-And-Send-Signal)** - Calculate encoding + sending fees
- **[Get Fee For Send Signal With Annotations](Get-Fee-For-Send-Signal-With-Annotations)** - Calculate annotation fees

## Authentication

Most WhiteFlag endpoints do not require authentication as they are protocol-level operations. However, some endpoints that interact with user data or blockchain operations require Knox token authentication:

```
Authorization: Token your_auth_token_here
```

## WhiteFlag Message Structure

WhiteFlag messages follow a standardized format:

```json
{
  "prefix": "WF",
  "version": "1",
  "encryptionIndicator": "0",
  "duressIndicator": "0", 
  "messageCode": "A",
  "referenceIndicator": "0",
  "referencedMessage": "0000000000000000000000000000000000000000000000000000000000000000",
  "verificationMethod": "1",
  "verificationData": "your_verification_data"
}
```

### Message Codes
- **A**: Authentication
- **K**: Key exchange/cryptographic data
- **T**: Test message
- **E**: Emergency signal
- **P**: Protective signal
- **S**: Status signal
- **I**: Infrastructure signal
- **M**: Mission signal
- **R**: Request signal

## Usage Flow

### 1. Basic Message Operations
```bash
# Encode a WhiteFlag message
curl -X POST https://fennel.network/api/v1/whiteflag/encode/ \
  -H "Content-Type: application/json" \
  -d '{"messageCode":"T","verificationMethod":"1","verificationData":"test"}'

# Decode a WhiteFlag message
curl -X POST https://fennel.network/api/v1/whiteflag/decode/ \
  -H "Content-Type: application/json" \
  -d '{"message":"encoded_message_hex"}'
```

### 2. Authentication Flow
```bash
# Create authentication message
curl -X POST https://fennel.network/api/v1/whiteflag/authenticate/ \
  -H "Content-Type: application/json" \
  -d '{"verificationMethod":"1","verificationData":"your_data"}'

# Discontinue authentication
curl -X POST https://fennel.network/api/v1/whiteflag/discontinue_authentication/ \
  -H "Content-Type: application/json" \
  -d '{"referencedMessage":"previous_auth_hash","verificationMethod":"1","verificationData":"your_data"}'
```

### 3. Token Generation
```bash
# Generate shared token
curl -X GET https://fennel.network/api/v1/whiteflag/generate_shared_token/

# Generate public token
curl -X POST https://fennel.network/api/v1/whiteflag/generate_public_token/ \
  -H "Content-Type: application/json" \
  -d '{"sharedToken":"uuid","address":"blockchain_address"}'
```

## Dependencies

The WhiteFlag endpoints rely on:
- **WhiteFlag CLI Service**: For message encoding/decoding operations
- **Knox Authentication**: For authenticated operations
- **PostgreSQL Database**: For signal storage and management
- **Fennel Blockchain**: For on-chain message storage
- **Cryptographic Libraries**: For token generation and verification
