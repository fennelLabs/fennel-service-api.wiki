# Get Address

```HTTP
POST /v1/fennel/get_address/
```

Retrieves the blockchain address for the authenticated user's account. This address is needed for receiving tokens and can be shared with others.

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
  "address": "5GrwvaEF5zXb26Fz9rcQpDWS57CtERHpNehXCPcNoHGKutQY"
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
curl -X POST https://fennel.network/api/v1/fennel/get_address/ \
  -H "Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b" \
  -H "Content-Type: application/json"
```

## Notes

- The address is generated from your blockchain account's mnemonic seed phrase
- This address can be safely shared with others for receiving tokens
- The address follows Substrate/Polkadot SS58 address format
- If the address is not cached, it will be fetched from the subservice and stored
- This endpoint requires the Fennel subservice to be operational
- The address is unique and permanent for each user account
