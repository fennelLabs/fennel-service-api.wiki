# Sync Signal

```HTTP
POST /v1/fennel/sync_signal/
```

Attempts to send a previously unsynced signal to the blockchain. This endpoint is used to retry signals that failed to sync due to insufficient balance or network issues.

## Authentication

This endpoint requires authentication. Include your token in the Authorization header:

```
Authorization: Token your_auth_token_here
```

## Prerequisites

- User must have created a blockchain account using `/v1/fennel/create_account/`
- User must have sufficient balance to cover transaction fees

## Request Body

```json
{
  "id": "integer"
}
```

### Parameters

- **id** (integer, required): The signal ID to sync to the blockchain

## Response

### Success Response (200 OK)

```json
{
  "hash": "0x3efb4e0cfa83122b242634254c1920a769d615dfcc4c670bb53eb6f12843c3ae",
  "balance": "999500000000000",
  "signal_id": 42,
  "synced": true
}
```

### Error Response (400 Bad Request)

```json
{
  "error": "sender is not current user"
}
```

```json
{
  "error": "insufficient balance",
  "balance": "1000000000000",
  "fee": "500000000000",
  "signal_id": 42,
  "synced": false,
  "signal": "saved as unsynced. call /v1/fennel/sync_signal to complete the transaction"
}
```

## Example Usage

```bash
curl -X POST https://fennel.network/api/v1/fennel/sync_signal/ \
  -H "Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b" \
  -H "Content-Type: application/json" \
  -d '{
    "id": 42
  }'
```

## Notes

- Only the original sender can sync their own signals
- The signal must exist and be in an unsynced state
- Sufficient balance is required to cover transaction fees
- Use `/v1/fennel/get_unsynced_signals/` to find signals that need syncing
- Successfully synced signals will have a blockchain transaction hash
- This endpoint requires the Fennel subservice to be operational
- Once synced, the signal becomes publicly visible on the blockchain
