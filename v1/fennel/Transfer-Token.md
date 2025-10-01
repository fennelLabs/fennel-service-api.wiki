# Transfer Token

```HTTP
POST /v1/fennel/transfer_token/
```

Transfers tokens from the authenticated user's account to another blockchain address. This creates a blockchain transaction that moves FNL tokens between accounts.

## Authentication

This endpoint requires authentication. Include your token in the Authorization header:

```
Authorization: Token your_auth_token_here
```

## Prerequisites

- User must have created a blockchain account using `/v1/fennel/create_account/`
- User must have sufficient balance to cover amount + transaction fee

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
  "hash": "0x3efb4e0cfa83122b242634254c1920a769d615dfcc4c670bb53eb6f12843c3ae",
  "balance": "999500000000000"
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
  "error": "insufficient balance",
  "balance": "1000000000000",
  "fee": "500000000000"
}
```

## Example Usage

```bash
curl -X POST https://fennel.network/api/v1/fennel/transfer_token/ \
  -H "Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b" \
  -H "Content-Type: application/json" \
  -d '{
    "to": "5GrwvaEF5zXb26Fz9rcQpDWS57CtERHpNehXCPcNoHGKutQY",
    "amount": "1000000000000"
  }'
```

## Notes

- Amount must be specified in smallest units (planck): 1 FNL = 1,000,000,000,000 planck
- Transaction fees are automatically deducted from your balance
- The transaction hash can be used to track the transfer on the blockchain
- Balance is updated and returned after the successful transfer
- Use `/v1/fennel/get_fee_for_transfer_token/` first to check fees
- This endpoint requires the Fennel subservice to be operational
- Transfers are irreversible once confirmed on the blockchain
