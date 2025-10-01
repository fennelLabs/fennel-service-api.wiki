# Create Account

```HTTP
POST /v1/fennel/create_account/
```

Creates a new blockchain account for the authenticated user. This generates a mnemonic seed phrase and associates it with the user's account, enabling them to interact with the Fennel blockchain.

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
true
```

### Error Response (400 Bad Request)

```json
{
  "error": "user already has an account",
  "fix": "you can make other calls to /v1/fennel to get the address and balance"
}
```

## Example Usage

```bash
curl -X POST https://fennel.network/api/v1/fennel/create_account/ \
  -H "Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b" \
  -H "Content-Type: application/json"
```

## Notes

- This endpoint must be called before using any other blockchain-related endpoints
- Each user can only have one blockchain account
- The mnemonic seed phrase is securely stored and managed by the API
- After creating an account, use `/v1/fennel/get_address/` to get your blockchain address
- The response `true` indicates the account was created successfully
- If an account already exists, the endpoint returns an error with guidance
- This endpoint requires the Fennel subservice to be operational