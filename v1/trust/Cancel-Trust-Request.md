# Cancel Trust Request

```HTTP
POST /v1/trust/cancel_trust_request/
```

Cancels a pending trust request that was previously sent to another user. This endpoint allows users to revoke their trust requests before the target user has a chance to respond.

## Authentication

This endpoint requires authentication. Include your token in the Authorization header:

```
Authorization: Token your_auth_token_here
```

## Prerequisites

- User must have a blockchain account (mnemonic created)
- User must have sufficient FNL token balance for transaction fees
- Trust request must exist with the target user

## Request Body

```json
{
  "address": "string"
}
```

### Parameters

- **address** (string, required): Blockchain address of the user whose trust request to cancel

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
curl -X POST https://fennel.network/api/v1/trust/cancel_trust_request/ \
  -H "Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b" \
  -H "Content-Type: application/json" \
  -d '{
    "address": "5GrwvaEF5zXb26Fz9rcQpDWS57CtERHpNehXCPcNoHGKutQY"
  }'
```

## Processing Flow

1. **User Validation**: Validates the authenticated user has a blockchain account
2. **Address Validation**: Checks if the target address exists in the system
3. **Self-Trust Check**: Prevents users from cancelling trust requests to themselves
4. **Request Cancellation**: Deletes TrustRequest record from database
5. **Blockchain Operation**: Calls Fennel subservice to cancel trust request on blockchain
6. **Balance Update**: Retrieves updated balance after transaction
7. **Response**: Returns transaction hash and updated balance

## Trust Request Cancellation

### Database Cleanup
- Removes `TrustRequest` record from database
- Deletes the trust request entry
- No longer appears in target user's trust requests

### Blockchain Update
- Trust request cancellation is recorded on the Fennel blockchain
- Transaction hash is returned for verification
- Request cancellation is publicly verifiable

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

### Request Management
- Cancel trust requests that are no longer relevant
- Revoke requests due to changed circumstances
- Clean up pending trust requests

### Relationship Changes
- Cancel requests when relationships change
- Revoke requests for security reasons
- Manage trust request lifecycle

### User Control
- Provide users control over their trust requests
- Allow request modification through cancellation
- Maintain user autonomy in trust relationships

## Trust Request Lifecycle

### 1. Send Trust Request
```bash
curl -X POST https://fennel.network/api/v1/trust/request_trust/ \
  -H "Authorization: Token your_token" \
  -d '{"address": "target_user_address"}'
```

### 2. Cancel Trust Request (if needed)
```bash
curl -X POST https://fennel.network/api/v1/trust/cancel_trust_request/ \
  -H "Authorization: Token your_token" \
  -d '{"address": "target_user_address"}'
```

### 3. Target User Issues Trust (if request still exists)
```bash
curl -X POST https://fennel.network/api/v1/trust/issue_trust/ \
  -H "Authorization: Token target_user_token" \
  -d '{"address": "requesting_user_address"}'
```

## Security Considerations

### Self-Trust Prevention
- System prevents users from cancelling trust requests to themselves
- Validates address against authenticated user's address
- Returns clear error message for invalid operations

### Address Validation
- Validates target address exists in the system
- Prevents operations on non-existent users
- Ensures data integrity

### Request Ownership
- Only the requesting user can cancel their own trust requests
- Target user cannot cancel requests sent to them
- Maintains proper request ownership

## Impact of Request Cancellation

### Database Changes
- TrustRequest record is deleted
- Request no longer appears in target user's requests
- Trust request is completely removed

### Blockchain Changes
- Request cancellation is recorded on blockchain
- Public verification of request cancellation
- Immutable record of request cancellation

### Network Impact
- Target user no longer sees the trust request
- Request cannot be accepted or ignored
- Trust relationship cannot be established from this request

## Integration with Trust System

### Trust Requests
- Removes entry from target user's trust requests
- No longer visible via `/v1/trust/get_trust_requests/`
- Trust request is completely cancelled

### Trust Establishment
- Cancelled requests cannot lead to trust establishment
- Target user cannot accept cancelled requests
- Request cancellation is final

## Fee Requirements

### Transaction Fees
- Requires FNL token balance for blockchain transaction
- Fee amount varies based on network conditions
- Balance is checked and updated after operation

### Fee Calculation
- Use `/v1/trust/get_fee_for_cancel_trust_request/` to calculate fees
- Fee is deducted from user's balance
- Transaction is logged for audit purposes

## Notes

- Trust request cancellation is permanent and irreversible
- Only the requesting user can cancel their own requests
- Users cannot cancel trust requests to themselves
- All trust request cancellation operations require blockchain transaction fees
- Request cancellation is publicly verifiable on the blockchain
- Cancelled requests cannot be restored or re-sent
