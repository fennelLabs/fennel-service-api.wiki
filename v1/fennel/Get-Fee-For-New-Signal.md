# Get Fee For New Signal

```HTTP
POST /v1/fennel/get_fee_for_new_signal/
```

Calculates the blockchain transaction fee required to send a signal to the Fennel network. This fee estimation helps users determine if they have sufficient balance before sending a message.

## Authentication

This endpoint requires authentication. Include your token in the Authorization header:

```
Authorization: Token your_auth_token_here
```

## Prerequisites

- User must have created a blockchain account using `/v1/fennel/create_account/`

## Request Body

```json
{
  "signal": "string",
  "recipient_group": "string"
}
```

### Parameters

- **signal** (string, required): The message content to send
- **recipient_group** (string, optional): API group name for private messaging

## Response

### Success Response (200 OK)

```json
{
  "fee": "500000000000",
  "balance": "1000000000000"
}
```

### Error Response (400 Bad Request)

```json
{
  "error": "user does not have a blockchain account",
  "fix": "call /api/v1/fennel/create_account first"
}
```

```json
{
  "error": {
    "signal": ["This field is required."]
  }
}
```

## Example Usage

```bash
curl -X POST https://fennel.network/api/v1/fennel/get_fee_for_new_signal/ \
  -H "Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b" \
  -H "Content-Type: application/json" \
  -d '{
    "signal": "This is a test message"
  }'
```

## Notes

- Fee is calculated based on message size and current network conditions
- Fee amount is returned in smallest units (planck)
- Current account balance is also included in the response
- Use this endpoint before sending signals to ensure sufficient balance
- The fee calculation is recorded in the transaction history
- This endpoint requires the Fennel subservice to be operational
- Fees may vary based on network congestion and message complexity
