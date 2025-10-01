# Get Fee for Remove Trust

```HTTP
POST /v1/trust/get_fee_for_remove_trust/
```

Calculates the transaction fee required to remove trust from another user. This endpoint allows users to check the cost before performing the trust removal operation.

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

- **address** (string, required): Blockchain address of the user to remove trust from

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
curl -X POST https://fennel.network/api/v1/trust/get_fee_for_remove_trust/ \
  -H "Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b" \
  -H "Content-Type: application/json" \
  -d '{
    "address": "5GrwvaEF5zXb26Fz9rcQpDWS57CtERHpNehXCPcNoHGKutQY"
  }'
```

## Processing Flow

1. **User Validation**: Validates the authenticated user has a blockchain account
2. **Fee Calculation**: Calls Fennel subservice to calculate trust removal fee
3. **Transaction Logging**: Creates Transaction record for audit purposes
4. **Balance Check**: Retrieves current user balance
5. **Response**: Returns calculated fee and current balance

## Fee Information

### Fee Calculation
- **Fee**: Transaction fee in FNL tokens required for trust removal
- **Balance**: Current FNL token balance of the user
- **Calculation**: Based on current network conditions and transaction complexity

### Transaction Logging
- Creates Transaction record with function "remove_trust"
- Logs fee amount for audit purposes
- Records payload size and timestamp

## Use Cases

### Fee Planning
- Check transaction costs before removing trust
- Plan trust removal operations based on available balance
- Budget for trust network management

### Balance Management
- Verify sufficient balance for trust removal operations
- Monitor token balance for trust activities
- Plan token usage for trust management

### Cost Analysis
- Analyze costs of trust removal operations
- Compare fees across different operations
- Optimize trust network management costs

## Trust Removal Workflow

### 1. Check Fee
```bash
curl -X POST https://fennel.network/api/v1/trust/get_fee_for_remove_trust/ \
  -H "Authorization: Token your_token" \
  -d '{"address": "target_user_address"}'
```

### 2. Remove Trust (if sufficient balance)
```bash
curl -X POST https://fennel.network/api/v1/trust/remove_trust/ \
  -H "Authorization: Token your_token" \
  -d '{"address": "target_user_address"}'
```

### 3. Verify Trust Removal
```bash
curl -X GET https://fennel.network/api/v1/trust/get_trust_connections/ \
  -H "Authorization: Token your_token"
```

## Integration with Trust System

### Trust Removal
- Fee calculation for trust removal operations
- Used before calling `/v1/trust/remove_trust/`
- Enables informed trust removal decisions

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
- Trust removal operations have standard fees
- Predictable fee structure

## Notes

- Fee calculation does not perform the actual trust removal
- Fees are calculated in real-time based on network conditions
- Balance is current as of the fee calculation request
- Transaction logging occurs even for fee calculation
- Use this endpoint to plan trust removal operations and verify costs
