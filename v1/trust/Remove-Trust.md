# Remove Trust

```HTTP
POST /v1/trust/remove_trust/
```

Removes an existing trust relationship with another user. This endpoint revokes trust that was previously issued, removing the trust connection from both the database and the blockchain.

## Authentication

This endpoint requires authentication. Include your token in the Authorization header:

```
Authorization: Token your_auth_token_here
```

## Prerequisites

- User must have a blockchain account (mnemonic created)
- User must have sufficient FNL token balance for transaction fees
- Trust relationship must exist with the target user

## Request Body

```json
{
  "address": "string"
}
```

### Parameters

- **address** (string, required): Blockchain address of the user to remove trust from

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
curl -X POST https://fennel.network/api/v1/trust/remove_trust/ \
  -H "Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b" \
  -H "Content-Type: application/json" \
  -d '{
    "address": "5GrwvaEF5zXb26Fz9rcQpDWS57CtERHpNehXCPcNoHGKutQY"
  }'
```

## Processing Flow

1. **User Validation**: Validates the authenticated user has a blockchain account
2. **Address Validation**: Checks if the target address exists in the system
3. **Self-Trust Check**: Prevents users from removing trust from themselves
4. **Trust Removal**: Deletes TrustConnection record from database
5. **Blockchain Operation**: Calls Fennel subservice to remove trust from blockchain
6. **Balance Update**: Retrieves updated balance after transaction
7. **Response**: Returns transaction hash and updated balance

## Trust Removal Process

### Database Cleanup
- Removes `TrustConnection` record from database
- Deletes the trust relationship entry
- No longer appears in trust connections list

### Blockchain Update
- Trust removal is recorded on the Fennel blockchain
- Transaction hash is returned for verification
- Trust relationship is publicly revoked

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

### Trust Revocation
- Remove trust from users who no longer deserve it
- Revoke trust due to changed circumstances
- Clean up trust relationships

### Relationship Management
- Manage trust network connections
- Remove outdated trust relationships
- Maintain current trust network

### Security Management
- Remove trust from compromised users
- Revoke trust for security reasons
- Maintain trust network integrity

## Security Considerations

### Self-Trust Prevention
- System prevents users from removing trust from themselves
- Validates address against authenticated user's address
- Returns clear error message for invalid operations

### Address Validation
- Validates target address exists in the system
- Prevents operations on non-existent users
- Ensures data integrity

### Blockchain Security
- Trust removal is recorded on immutable blockchain
- Transaction hash provides verification
- Public transparency of trust revocation

## Impact of Trust Removal

### Database Changes
- TrustConnection record is deleted
- User no longer appears in trust connections
- Trust relationship is completely removed

### Blockchain Changes
- Trust removal is recorded on blockchain
- Public verification of trust revocation
- Immutable record of trust removal

### Network Impact
- Trust relationship no longer exists
- User loses trusted status
- Network trust metrics are updated

## Integration with Trust System

### Trust Connections
- Removes entry from user's trust connections
- No longer visible via `/v1/trust/get_trust_connections/`
- Trust relationship is completely severed

### Trust Verification
- Trust relationship no longer exists
- `/v1/trust/check_if_trust_exists/` will return false
- Public verification shows trust removal

## Fee Requirements

### Transaction Fees
- Requires FNL token balance for blockchain transaction
- Fee amount varies based on network conditions
- Balance is checked and updated after operation

### Fee Calculation
- Use `/v1/trust/get_fee_for_remove_trust/` to calculate fees
- Fee is deducted from user's balance
- Transaction is logged for audit purposes

## Notes

- Trust removal is permanent and irreversible
- Trust history remains on the blockchain
- Users cannot remove trust from themselves
- All trust removal operations require blockchain transaction fees
- Trust removal is publicly verifiable on the blockchain
- Removing trust does not affect other trust relationships
