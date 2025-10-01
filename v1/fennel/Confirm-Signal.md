# Confirm Signal

```HTTP
POST /v1/fennel/confirm_signal/
```

Records a confirmation that the authenticated user has seen and acknowledged a specific signal. This is an off-chain action used for tracking message receipt and acknowledgment.

## Authentication

This endpoint requires authentication. Include your token in the Authorization header:

```
Authorization: Token your_auth_token_here
```

## Request Body

```json
{
  "id": "integer"
}
```

### Parameters

- **id** (integer, required): The signal ID to confirm

## Response

### Success Response (200 OK)

```json
{
  "status": "ok"
}
```

### Error Response (404 Not Found)

Returns 404 if the signal ID does not exist.

## Example Usage

```bash
curl -X POST https://fennel.network/api/v1/fennel/confirm_signal/ \
  -H "Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b" \
  -H "Content-Type: application/json" \
  -d '{
    "id": 42
  }'
```

## Notes

- This is an off-chain action - no blockchain transaction is created
- Confirmations are used for tracking message acknowledgment between users
- Each user can only confirm a signal once (database constraint prevents duplicates)
- Confirmations are included when retrieving signals via other endpoints
- This endpoint is primarily used for WhiteFlag protocol workflows
- Confirmations help establish message receipt and response chains
- The confirmation is immediately visible in signal queries
