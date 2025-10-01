# Get Fee for Cancel Trust Request

```HTTP
POST /v1/trust/get_fee_for_cancel_trust_request/
```

Calculates the transaction fee required to cancel a pending trust request. This endpoint allows users to check the cost before performing the trust request cancellation operation.

## Authentication

This endpoint requires authentication. Include your token in the Authorization header:

```
Authorization: Token your_auth_token_here
```

## Prerequisites

- User must have a blockchain account (mnemonic created)
- Target user must exist and have a blockchain address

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
  "fee": 1000000,
  "balance": 5000000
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
curl -X POST https://fennel.network/api/v1/trust/get_fee_for_cancel_trust_request/ \
  -H "Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b" \
  -H "Content-Type: application/json" \
  -d '{
    "address": "5GrwvaEF5zXb26Fz9rcQpDWS57CtERHpNehXCPcNoHGKutQY"
  }'
```

## Processing Flow

1. **User Validation**: Validates the authenticated user has a blockchain account
2. **Fee Calculation**: Calls Fennel subservice to calculate trust request cancellation fee
3. **Transaction Logging**: Creates Transaction record for audit purposes
4. **Balance Check**: Retrieves current user balance
5. **Response**: Returns calculated fee and current balance

## Fee Information

### Fee Calculation
- **Fee**: Transaction fee in FNL tokens required for trust request cancellation
- **Balance**: Current FNL token balance of the user
- **Calculation**: Based on current network conditions and transaction complexity

### Transaction Logging
- Creates Transaction record with function "cancel_trust_request"
- Logs fee amount for audit purposes
- Records payload size and timestamp

## Use Cases

### Fee Planning
- Check transaction costs before cancelling trust request
- Plan trust request cancellation operations based on available balance
- Budget for trust network management

### Balance Management
- Verify sufficient balance for trust request cancellation operations
- Monitor token balance for trust activities
- Plan token usage for trust management

### Cost Analysis
- Analyze costs of trust request cancellation operations
- Compare fees across different operations
- Optimize trust network management costs

## Trust Request Cancellation Workflow

### 1. Check Fee
```bash
curl -X POST https://fennel.network/api/v1/trust/get_fee_for_cancel_trust_request/ \
  -H "Authorization: Token your_token" \
  -d '{"address": "target_user_address"}'
```

### 2. Cancel Trust Request (if sufficient balance)
```bash
curl -X POST https://fennel.network/api/v1/trust/cancel_trust_request/ \
  -H "Authorization: Token your_token" \
  -d '{"address": "target_user_address"}'
```

### 3. Verify Request Cancellation
```bash
# Target user will no longer see the request
curl -X GET https://fennel.network/api/v1/trust/get_trust_requests/ \
  -H "Authorization: Token target_user_token"
```

## Integration with Trust System

### Trust Request Cancellation
- Fee calculation for trust request cancellation operations
- Used before calling `/v1/trust/cancel_trust_request/`
- Enables informed trust request cancellation decisions

### Balance Management
- Provides current balance information
- Enables balance verification before operations
- Supports token management for trust activities

### Transaction Tracking
- Logs transaction fees for audit purposes
- Creates Transaction records for tracking
- Enables fee analysis and optimization

## Error Conditions

### Service Unavailable
**500 Server Error**: Fennel subservice is not accessible or responding

### Invalid Address
**400 Bad Request**: The specified blockchain address does not exist

### Insufficient Data
**400 Bad Request**: Required parameters are missing or invalid

## Security Considerations

### Fee Transparency
- Provides transparent fee calculation
- Enables informed decision making
- Prevents unexpected transaction costs

### Balance Privacy
- Shows current balance for fee planning
- Enables balance verification
- Maintains appropriate information disclosure

## Fee Properties

### Dynamic Pricing
- Fees vary based on network conditions
- Real-time fee calculation
- Network congestion affects fee amounts

### Transaction Complexity
- Fee based on transaction complexity
- Trust request cancellation operations have standard fees
- Predictable fee structure

## Notes

- Fee calculation does not perform the actual trust request cancellation
- Fees are calculated in real-time based on network conditions
- Balance is current as of the fee calculation request
- Transaction logging occurs even for fee calculation
- Use this endpoint to plan trust request cancellation operations and verify costs
