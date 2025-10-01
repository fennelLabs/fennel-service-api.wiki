# Send New Signal

```HTTP
POST /v1/fennel/send_new_signal/
```

Sends a signal (message) to the Fennel blockchain. This endpoint handles both WhiteFlag protocol messages and general text messages, with optional privacy controls through recipient groups.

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

- **signal** (string, required): The message content to send to the blockchain
- **recipient_group** (string, optional): API group name for private message visibility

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
  "error": "user does not have a blockchain account",
  "fix": "call /api/v1/fennel/create_account first"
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
curl -X POST https://fennel.network/api/v1/fennel/send_new_signal/ \
  -H "Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b" \
  -H "Content-Type: application/json" \
  -d '{
    "signal": "This is a test message",
    "recipient_group": "MyAPIGroup"
  }'
```

## Notes

- Signals can be plain text or encoded WhiteFlag protocol messages
- Transaction fees are automatically calculated and deducted
- If balance is insufficient, the signal is saved as "unsynced" and can be sent later
- The `recipient_group` parameter controls message visibility in API responses
- Use `/v1/fennel/get_fee_for_new_signal/` first to check fees
- This endpoint requires the Fennel subservice to be operational
- Successfully sent signals are immediately available on the blockchain
