# Get Signals

```HTTP
GET /v1/fennel/get_signals/
GET /v1/fennel/get_signals/{count}/
```

Retrieves signals (messages) from the Fennel blockchain that are visible to the authenticated user. Supports filtering, searching, and pagination options.

## Authentication

This endpoint requires authentication. Include your token in the Authorization header:

```
Authorization: Token your_auth_token_here
```

## URL Parameters

- **count** (integer, optional): Limit the number of signals returned

## Query Parameters

- **include-inactive** (boolean, optional): Include discontinued/inactive signals
- **title** (string, optional): Search in signal text and body
- **author** (string, optional): Filter by sender username (comma-separated for multiple)
- **message_type** (string, optional): Filter by WhiteFlag message code (comma-separated)
- **infrastructure_type** (string, optional): Filter by WhiteFlag subject code (comma-separated)
- **start** (integer, optional): Start signal ID for range filtering
- **end** (integer, optional): End signal ID for range filtering

## Response

### Success Response (200 OK)

```json
[
  {
    "id": 42,
    "tx_hash": "3efb4e0cfa83122b242634254c1920a769d615dfcc4c670bb53eb6f12843c3ae",
    "signal_text": "This is a test message",
    "timestamp": "2025-09-25T01:30:00Z",
    "mempool_timestamp": "2025-09-25T01:29:55Z",
    "sender": {
      "id": 1,
      "username": "admin",
      "email": "admin@example.com",
      "keys": {
        "id": 1,
        "address": "5GrwvaEF5zXb26Fz9rcQpDWS57CtERHpNehXCPcNoHGKutQY",
        "blockchain_public_key": "0x...",
        "balance": "1000000000000",
        "public_diffie_hellman_key": "04a1b2c3..."
      }
    },
    "synced": true,
    "references": [],
    "confirmations": []
  }
]
```

## Example Usage

```bash
# Get all signals
curl -X GET https://fennel.network/api/v1/fennel/get_signals/ \
  -H "Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b"

# Get latest 10 signals
curl -X GET https://fennel.network/api/v1/fennel/get_signals/10/ \
  -H "Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b"

# Search for signals containing "test"
curl -X GET "https://fennel.network/api/v1/fennel/get_signals/?title=test" \
  -H "Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b"

# Filter by author
curl -X GET "https://fennel.network/api/v1/fennel/get_signals/?author=admin" \
  -H "Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b"
```

## Notes

- Signals are returned in reverse chronological order (newest first)
- Only signals visible to your API groups are included
- Inactive signals are excluded by default unless `include-inactive=True`
- Search parameters support partial matching and are case-insensitive
- Multiple authors/types can be specified with comma separation
- Range filtering uses signal IDs, not timestamps
- Each signal includes sender information and blockchain metadata
- Referenced signals and confirmations are included in the response
