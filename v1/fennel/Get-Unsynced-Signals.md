# Get Unsynced Signals

```HTTP
GET /v1/fennel/get_unsynced_signals/
```

Retrieves signals that were created but failed to sync to the blockchain due to insufficient balance or network issues. These signals can be retried later using the sync endpoint.

## Authentication

This endpoint requires authentication. Include your token in the Authorization header:

```
Authorization: Token your_auth_token_here
```

## Request Body

This endpoint does not require a request body.

## Response

### Success Response (200 OK)

```json
[
  {
    "id": 42,
    "tx_hash": null,
    "signal_text": "This is an unsynced message",
    "timestamp": "2025-09-25T01:30:00Z",
    "mempool_timestamp": null,
    "sender": {
      "id": 1,
      "username": "admin",
      "email": "admin@example.com",
      "keys": {
        "id": 1,
        "address": "5GrwvaEF5zXb26Fz9rcQpDWS57CtERHpNehXCPcNoHGKutQY",
        "balance": "1000000000000"
      }
    },
    "synced": false,
    "references": [],
    "confirmations": []
  }
]
```

## Example Usage

```bash
curl -X GET https://fennel.network/api/v1/fennel/get_unsynced_signals/ \
  -H "Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b"
```

## Notes

- Only returns signals where `synced = false`
- These signals exist in the database but not on the blockchain
- Common reasons for unsynced signals: insufficient balance, network issues
- Use `/v1/fennel/sync_signal/` to retry sending these signals to the blockchain
- Unsynced signals have `tx_hash = null` and `mempool_timestamp = null`
- Only signals sent by the authenticated user are returned
- Once synced successfully, signals will no longer appear in this list
- Check your balance before attempting to sync signals
