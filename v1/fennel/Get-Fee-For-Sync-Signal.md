# Get Fee For Sync Signal

```HTTP
POST /v1/fennel/get_fee_for_sync_signal/
```

Calculates the blockchain transaction fee required to sync a previously unsynced signal to the blockchain. This helps users determine if they have sufficient balance before attempting to sync.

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
  "id": "integer"
}
```

### Parameters

- **id** (integer, required): The signal ID to calculate sync fee for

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

### Error Response (404 Not Found)

Returns 404 if the signal ID does not exist.

## Example Usage

```bash
curl -X POST https://fennel.network/api/v1/fennel/get_fee_for_sync_signal/ \
  -H "Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b" \
  -H "Content-Type: application/json" \
  -d '{
    "id": 42
  }'
```

## Notes

- Fee is calculated based on the signal content and current network conditions
- Fee amount is returned in smallest units (planck)
- Current account balance is also included in the response
- Use this endpoint before calling `/v1/fennel/sync_signal/`
- The fee calculation is recorded in the transaction history
- This endpoint requires the Fennel subservice to be operational
- Only works for signals that belong to the authenticated user
