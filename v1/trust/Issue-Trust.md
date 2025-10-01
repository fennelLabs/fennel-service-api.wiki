# Issue Trust

```HTTP
POST /v1/trust/issue_trust/
```

Issues trust to another user on the blockchain. This endpoint establishes a trust relationship between the authenticated user and the specified target user, recording the trust on the Fennel blockchain.

## Authentication

This endpoint requires authentication. Include your token in the Authorization header:

```
Authorization: Token your_auth_token_here
```

## Prerequisites

- User must have a blockchain account (mnemonic created)
- User must have sufficient FNL token balance for transaction fees
- Target user must exist and have a blockchain address

## Request Body

```json
{
  "address": "string"
}
```

### Parameters

- **address** (string, required): Blockchain address of the user to trust

## Response

### Success Response (200 OK)

```json
{
  "tx_hash": "0x1234567890abcdef1234567890abcdef1234567890abcdef1234567890abcdef",
  "balance": 1000000
}
```

### Error Response (400 Bad Request)

```json
{
  "error": "user cannot trust themselves"
}
```

```json
{
  "error": "user does not exist"
}
```

### Error Response (500 Server Error)

```html
<!doctype html>
<html lang="en">
<head>
  <title>Server Error (500)</title>
</head>
<body>
  <h1>Server Error (500)</h1><p></p>
</body>
</html>
```

## Example Usage

```bash
curl -X POST https://fennel.network/api/v1/trust/issue_trust/ \
  -H "Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b" \
  -H "Content-Type: application/json" \
  -d '{
    "address": "5GrwvaEF5zXb26Fz9rcQpDWS57CtERHpNehXCPcNoHGKutQY"
  }'
```

## Processing Flow

1. **User Validation**: Validates the authenticated user has a blockchain account
2. **Address Validation**: Checks if the target address exists in the system
3. **Self-Trust Check**: Prevents users from trusting themselves
4. **Trust Creation**: Creates or updates TrustConnection record in database
5. **Blockchain Operation**: Calls Fennel subservice to record trust on blockchain
6. **Balance Update**: Retrieves updated balance after transaction
7. **Response**: Returns transaction hash and updated balance

## Trust Relationship

### Database Record
- Creates `TrustConnection` record linking user to trusted user
- Records timestamp of trust establishment
- Uses `update_or_create` to handle existing relationships

### Blockchain Record
- Trust relationship is recorded on the Fennel blockchain
- Transaction hash is returned for verification
- Trust is publicly verifiable on the blockchain

## Error Conditions

### Self-Trust Prevention
```json
{
  "error": "user cannot trust themselves"
}
```
**Cause**: The target address matches the authenticated user's address

### User Not Found
```json
{
  "error": "user does not exist"
}
```
**Cause**: The specified blockchain address does not exist in the system

### Service Unavailable
**500 Server Error**: Fennel subservice is not accessible or responding

### Insufficient Balance
**400 Bad Request**: User does not have sufficient FNL tokens for transaction fee

## Use Cases

### Direct Trust Establishment
- Issue trust to known users
- Establish trust relationships for verification
- Build trust network connections

### Identity Verification
- Trust users for identity verification purposes
- Establish credibility through trust relationships
- Build reputation in the network

### Access Control
- Use trust relationships for access control
- Implement trust-based permissions
- Build secure networks based on trust

## Security Considerations

### Self-Trust Prevention
- System prevents users from trusting themselves
- Validates address against authenticated user's address
- Returns clear error message for self-trust attempts

### Address Validation
- Validates target address exists in the system
- Prevents trust to non-existent users
- Ensures data integrity

### Blockchain Security
- Trust is recorded on immutable blockchain
- Transaction hash provides verification
- Public transparency of trust relationships

## Integration with Trust System

### Trust Connections
- Creates entry in user's trust connections
- Can be viewed via `/v1/trust/get_trust_connections/`
- Establishes unidirectional trust relationship

### Trust Verification
- Trust relationship can be verified via `/v1/trust/check_if_trust_exists/`
- Publicly verifiable on the blockchain
- Immutable trust history

## Fee Requirements

### Transaction Fees
- Requires FNL token balance for blockchain transaction
- Fee amount varies based on network conditions
- Balance is checked and updated after operation

### Fee Calculation
- Use `/v1/trust/get_fee_for_issue_trust/` to calculate fees
- Fee is deducted from user's balance
- Transaction is logged for audit purposes

## Notes

- Trust relationships are unidirectional (A trusts B ≠ B trusts A)
- Trust is recorded on the blockchain for transparency
- Users cannot trust themselves
- Trust relationships can be removed but history remains
- All trust operations require blockchain transaction fees
- Trust is publicly verifiable by anyone on the blockchain
