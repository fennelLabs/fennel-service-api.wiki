# Request Trust

```HTTP
POST /v1/trust/request_trust/
```

Requests trust from another user. This endpoint creates a trust request that the target user can choose to accept or ignore, providing a way to initiate trust relationships through requests rather than direct trust issuance.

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

- **address** (string, required): Blockchain address of the user to request trust from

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
curl -X POST https://fennel.network/api/v1/trust/request_trust/ \
  -H "Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b" \
  -H "Content-Type: application/json" \
  -d '{
    "address": "5GrwvaEF5zXb26Fz9rcQpDWS57CtERHpNehXCPcNoHGKutQY"
  }'
```

## Processing Flow

1. **User Validation**: Validates the authenticated user has a blockchain account
2. **Address Validation**: Checks if the target address exists in the system
3. **Self-Trust Check**: Prevents users from requesting trust from themselves
4. **Request Creation**: Creates or updates TrustRequest record in database
5. **Blockchain Operation**: Calls Fennel subservice to record trust request on blockchain
6. **Balance Update**: Retrieves updated balance after transaction
7. **Response**: Returns transaction hash and updated balance

## Trust Request Process

### Database Record
- Creates `TrustRequest` record linking requesting user to target user
- Records timestamp of trust request
- Uses `update_or_create` to handle existing requests

### Blockchain Record
- Trust request is recorded on the Fennel blockchain
- Transaction hash is returned for verification
- Request is publicly verifiable on the blockchain

### Target User Notification
- Target user can view the request via `/v1/trust/get_trust_requests/`
- Request appears in their incoming trust requests
- Target user can choose to issue trust or ignore the request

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

### Trust Initiation
- Request trust from users you want to establish relationships with
- Initiate trust relationships through formal requests
- Build trust network connections

### Professional Networking
- Request trust from colleagues or business partners
- Establish professional trust relationships
- Build credibility through trust requests

### Community Building
- Request trust from community members
- Build trust within organizations or groups
- Establish trust-based communities

## Trust Request Workflow

### 1. Send Trust Request
```bash
curl -X POST https://fennel.network/api/v1/trust/request_trust/ \
  -H "Authorization: Token your_token" \
  -d '{"address": "target_user_address"}'
```

### 2. Target User Views Requests
```bash
curl -X GET https://fennel.network/api/v1/trust/get_trust_requests/ \
  -H "Authorization: Token target_user_token"
```

### 3. Target User Issues Trust (Optional)
```bash
curl -X POST https://fennel.network/api/v1/trust/issue_trust/ \
  -H "Authorization: Token target_user_token" \
  -d '{"address": "requesting_user_address"}'
```

## Security Considerations

### Self-Trust Prevention
- System prevents users from requesting trust from themselves
- Validates address against authenticated user's address
- Returns clear error message for invalid operations

### Address Validation
- Validates target address exists in the system
- Prevents requests to non-existent users
- Ensures data integrity

### Request Management
- Users can cancel their own trust requests
- Target users can ignore requests
- No automatic trust establishment

## Integration with Trust System

### Trust Requests
- Creates entry in target user's trust requests
- Visible via `/v1/trust/get_trust_requests/`
- Can be cancelled via `/v1/trust/cancel_trust_request/`

### Trust Establishment
- Trust request does not automatically establish trust
- Target user must explicitly issue trust
- Request serves as a formal trust initiation

## Fee Requirements

### Transaction Fees
- Requires FNL token balance for blockchain transaction
- Fee amount varies based on network conditions
- Balance is checked and updated after operation

### Fee Calculation
- Use `/v1/trust/get_fee_for_request_trust/` to calculate fees
- Fee is deducted from user's balance
- Transaction is logged for audit purposes

## Notes

- Trust requests do not automatically establish trust relationships
- Target user must explicitly issue trust to complete the relationship
- Users cannot request trust from themselves
- Trust requests can be cancelled by the requesting user
- All trust request operations require blockchain transaction fees
- Trust requests are publicly verifiable on the blockchain
- Trust requests serve as formal trust initiation mechanisms
