# Get Account Balance

```HTTP
POST /v1/fennel/get_account_balance/
```

Retrieves the current token balance for the authenticated user's blockchain account. Returns the balance in the smallest unit (1 FNL = 1,000,000,000,000 smallest units).

## Authentication

This endpoint requires authentication. Include your token in the Authorization header:

```
Authorization: Token your_auth_token_here
```

## Prerequisites

- User must have created a blockchain account using `/v1/fennel/create_account/`

## Request Body

This endpoint does not require a request body.

## Response

### Success Response (200 OK)

```json
{
  "balance": 1000000000000
}
```

### Error Response (400 Bad Request)

```json
{
  "error": "user does not have a blockchain account",
  "fix": "call /api/v1/fennel/create_account first"
}
```

## Example Usage

```bash
curl -X POST https://fennel.network/api/v1/fennel/get_account_balance/ \
  -H "Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b" \
  -H "Content-Type: application/json"
```

## Notes

- Balance is returned in the smallest unit (planck): 1 FNL = 1,000,000,000,000 planck
- To convert to FNL: divide the balance by 1,000,000,000,000
- Example: balance 1000000000000 = 1 FNL
- The balance is fetched from the live blockchain via the subservice
- Balance is cached in the database for performance
- This endpoint requires the Fennel subservice to be operational
- Use this balance to determine if you can afford transaction fees
