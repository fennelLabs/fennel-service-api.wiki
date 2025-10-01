# Trust System

The Fennel API provides a comprehensive trust system that enables users to establish, manage, and verify trust relationships on the blockchain. This system implements a Web of Trust model where users can issue trust to others, request trust from others, and maintain trust connections for enhanced security and verification.

## Overview

The Trust System allows users to:
- Issue trust to other users on the blockchain
- Request trust from other users
- Remove existing trust relationships
- Cancel pending trust requests
- View trust connections and requests
- Check if trust relationships exist
- Calculate fees for all trust operations

## Available Endpoints

### Trust Management
- **[Issue Trust](Issue-Trust)** - Issue trust to another user
- **[Remove Trust](Remove-Trust)** - Remove existing trust relationship
- **[Check If Trust Exists](Check-If-Trust-Exists)** - Verify trust relationship

### Trust Requests
- **[Request Trust](Request-Trust)** - Request trust from another user
- **[Cancel Trust Request](Cancel-Trust-Request)** - Cancel pending trust request
- **[Get Trust Requests](Get-Trust-Requests)** - View incoming trust requests

### Trust Connections
- **[Get Trust Connections](Get-Trust-Connections)** - View established trust relationships

### Fee Calculation
- **[Get Fee for Issue Trust](Get-Fee-for-Issue-Trust)** - Calculate fee to issue trust
- **[Get Fee for Remove Trust](Get-Fee-for-Remove-Trust)** - Calculate fee to remove trust
- **[Get Fee for Request Trust](Get-Fee-for-Request-Trust)** - Calculate fee to request trust
- **[Get Fee for Cancel Trust Request](Get-Fee-for-Cancel-Trust-Request)** - Calculate fee to cancel trust request

## Authentication

All Trust endpoints require Knox token authentication:

```
Authorization: Token your_auth_token_here
```

## Prerequisites

- User must have a blockchain account (mnemonic created)
- User must have sufficient FNL token balance for transaction fees
- Target user must exist and have a blockchain address

## Trust System Architecture

### Trust Models

#### TrustConnection
```json
{
  "id": 1,
  "user": "trusting_user_id",
  "trusted_user": "trusted_user_id", 
  "timestamp": "2025-09-26T10:30:00Z"
}
```

#### TrustRequest
```json
{
  "id": 1,
  "user": "requesting_user_id",
  "trusted_user": "target_user_id",
  "timestamp": "2025-09-26T10:30:00Z"
}
```

### Trust Flow

#### 1. Issue Trust (Direct)
```bash
curl -X POST https://fennel.network/api/v1/trust/issue_trust/ \
  -H "Authorization: Token your_token" \
  -d '{
    "address": "target_user_blockchain_address"
  }'
```

#### 2. Request Trust (Indirect)
```bash
# Step 1: Request trust
curl -X POST https://fennel.network/api/v1/trust/request_trust/ \
  -H "Authorization: Token your_token" \
  -d '{
    "address": "target_user_blockchain_address"
  }'

# Step 2: Target user issues trust (if they choose to)
curl -X POST https://fennel.network/api/v1/trust/issue_trust/ \
  -H "Authorization: Token target_user_token" \
  -d '{
    "address": "requesting_user_blockchain_address"
  }'
```

#### 3. Remove Trust
```bash
curl -X POST https://fennel.network/api/v1/trust/remove_trust/ \
  -H "Authorization: Token your_token" \
  -d '{
    "address": "target_user_blockchain_address"
  }'
```

## Key Features

### Web of Trust
- Users can establish trust relationships with other users
- Trust is recorded on the blockchain for transparency
- Trust relationships can be viewed and verified by anyone
- Supports both direct trust issuance and trust requests

### Trust Verification
- Check if trust relationships exist between users
- View all trust connections for a user
- View incoming trust requests
- Blockchain-based trust verification

### Fee Management
- All trust operations require FNL token fees
- Fee calculation endpoints for all operations
- Balance checking after each operation
- Transaction logging for audit trails

## Security Considerations

### Self-Trust Prevention
- Users cannot trust themselves
- System validates against self-trust attempts
- Returns error for invalid self-trust operations

### Address Validation
- All operations require valid blockchain addresses
- System validates address existence before operations
- Returns error for non-existent addresses

### Balance Requirements
- Users must have sufficient FNL tokens for fees
- Balance is checked and returned after each operation
- Operations fail if insufficient balance

## Integration with Fennel Blockchain

### Blockchain Operations
- All trust operations are recorded on the Fennel blockchain
- Trust relationships are publicly verifiable
- Immutable trust history maintained

### Subservice Integration
- Trust operations use Fennel subservice for blockchain interaction
- Mnemonic-based authentication for blockchain operations
- Real-time balance updates after operations

## Use Cases

### Identity Verification
- Establish trust relationships for identity verification
- Build reputation through trusted connections
- Verify user authenticity through trust network

### Access Control
- Use trust relationships for access control
- Implement trust-based permissions
- Build secure networks based on trust

### Reputation Systems
- Track trust relationships for reputation scoring
- Identify highly trusted users in the network
- Build community-based trust metrics

## Dependencies

The Trust System relies on:
- **Fennel Blockchain**: For recording trust relationships
- **Fennel Subservice**: For blockchain operations
- **User Keys**: For blockchain account management
- **Transaction System**: For fee tracking and logging

## Notes

- Trust relationships are unidirectional (A trusts B ≠ B trusts A)
- Trust operations require blockchain transaction fees
- All trust data is publicly visible on the blockchain
- Trust relationships can be removed but history remains
- Users must have blockchain accounts to participate in trust system
