# Get Fee For Transfer Token

```HTTP
POST /v1/fennel/get_fee_for_transfer_token/
```

Calculates the blockchain transaction fee required to transfer tokens to another address. This fee estimation helps users determine if they have sufficient balance before attempting a transfer.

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
  "to": "string",
  "amount": "string"
}
```

### Parameters

- **to** (string, required): Recipient's blockchain address
- **amount** (string, required): Amount to transfer in smallest units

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
  "error": "subservice fee calculation failed",
  "status_code": 500
}
```

## Example Usage

```bash
curl -X POST https://fennel.network/api/v1/fennel/get_fee_for_transfer_token/ \
  -H "Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b" \
  -H "Content-Type: application/json" \
  -d '{
    "to": "5GrwvaEF5zXb26Fz9rcQpDWS57CtERHpNehXCPcNoHGKutQY",
    "amount": "1000000000000"
  }'
```

## Notes

- Fee is calculated dynamically based on current blockchain conditions
- Fee amount is returned in smallest units (planck)
- Both fee and current balance are included in the response
- Total cost = amount + fee (ensure balance covers both)
- Fees may vary based on network congestion and transaction complexity
- This endpoint requires the Fennel subservice to be operational
- The fee calculation is recorded in the transaction history for analytics
