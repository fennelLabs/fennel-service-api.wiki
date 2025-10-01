# Get Fee History

```HTTP
GET /v1/fennel/get_fee_history/
GET /v1/fennel/get_fee_history/{count}/
```

Retrieves historical transaction fee data from the Fennel network. This endpoint provides analytics on transaction costs and network usage patterns.

## Authentication

This endpoint requires authentication. Include your token in the Authorization header:

```
Authorization: Token your_auth_token_here
```

## URL Parameters

- **count** (integer, optional): Limit the number of fee records returned

## Request Body

This endpoint does not require a request body.

## Response

### Success Response (200 OK)

```json
[
  {
    "id": 1,
    "timestamp": "2025-09-25T01:30:00Z",
    "function": "send_new_signal",
    "payload_size": 25,
    "fee": "500000000000"
  },
  {
    "id": 2,
    "timestamp": "2025-09-25T01:25:00Z",
    "function": "transfer_token",
    "payload_size": 0,
    "fee": "250000000000"
  }
]
```

## Example Usage

```bash
# Get all fee history
curl -X GET https://fennel.network/api/v1/fennel/get_fee_history/ \
  -H "Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b"

# Get latest 5 fee records
curl -X GET https://fennel.network/api/v1/fennel/get_fee_history/5/ \
  -H "Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b"
```

## Notes

- Fee history is ordered by timestamp (newest first)
- Includes all transaction types: signals, transfers, trust operations
- Payload size indicates the data size that influenced the fee calculation
- Fee amounts are in smallest units (planck)
- Useful for analyzing network costs and usage patterns
- Data is collected from all fee calculation endpoints
- No filtering options available - returns global fee history
- Helps users understand typical transaction costs on the network
