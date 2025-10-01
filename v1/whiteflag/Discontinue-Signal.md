# WhiteFlag Discontinue Signal

```HTTP
POST /v1/whiteflag/discontinue_signal/<int:signal_id>/
```

Discontinues (retracts) a previously sent WhiteFlag signal by creating a discontinuation message and sending it to the blockchain. This operation marks the original signal as inactive and creates a permanent record of the discontinuation.

## Authentication

This endpoint requires authentication. Include your token in the Authorization header:

```
Authorization: Token your_auth_token_here
```

## Prerequisites

- User must have created a blockchain account using `/v1/fennel/create_account/`
- User must have sufficient balance to cover transaction fees
- The signal being discontinued must exist and be decodable

## URL Parameters

- **signal_id** (integer, required): The ID of the signal to discontinue

## Request Body

This endpoint does not require a request body.

## Response

### Success Response (200 OK)

```json
{
  "hash": "0x4f5c6d7e8f9a0b1c2d3e4f5a6b7c8d9e0f1a2b3c4d5e6f7a8b9c0d1e2f3a4b5c",
  "balance": "999250000000000",
  "signal_id": 124,
  "synced": true,
  "discontinuation_signal_id": 125,
  "original_signal_status": "discontinued"
}
```

### Error Response (400 Bad Request)

```json
{
  "message": "signal could not be decoded"
}
```

```json
{
  "error": "insufficient balance",
  "balance": "1000000000000",
  "fee": "750000000000"
}
```

### Error Response (404 Not Found)

Returns 404 if the signal ID does not exist.

## Example Usage

```bash
# Discontinue signal ID 42
curl -X POST https://fennel.network/api/v1/whiteflag/discontinue_signal/42/ \
  -H "Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b" \
  -H "Content-Type: application/json"

# Discontinue emergency signal that needs correction
curl -X POST https://fennel.network/api/v1/whiteflag/discontinue_signal/123/ \
  -H "Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b" \
  -H "Content-Type: application/json"
```

## Processing Flow

1. **Signal Retrieval**: Fetches the original signal from the database
2. **Decoding**: Decodes the original WhiteFlag message to extract structure
3. **Discontinuation Creation**: Creates discontinuation message with:
   - Same messageCode as original
   - Same text content as original
   - referenceIndicator "4" (discontinuation)
   - referencedMessage pointing to original signal's transaction hash
4. **Database Storage**: Creates new Signal record for discontinuation
5. **Reference Linking**: Links discontinuation signal to original signal
6. **Blockchain Transmission**: Sends discontinuation message to blockchain
7. **Status Update**: Marks original signal as inactive (active = false)
8. **Response**: Returns transaction details and status

## Discontinuation Message Structure

The discontinuation message includes:
- **prefix**: "WF"
- **version**: "1"
- **encryptionIndicator**: "0" (discontinuation messages are unencrypted)
- **duressIndicator**: "0"
- **messageCode**: Same as the original signal
- **text**: Same text content as the original signal  
- **referenceIndicator**: "4" (Discontinuation reference)
- **referencedMessage**: Transaction hash of the original signal

## Use Cases

### Emergency Response Updates
- Retract outdated emergency alerts
- Update emergency status information
- Correct mistaken emergency declarations

### Operational Changes
- Discontinue completed missions
- Update infrastructure status
- Modify protection area declarations

### Error Correction
- Retract signals sent in error
- Correct operational mistakes
- Update incorrect information

### Status Management
- Mark operations as complete
- Update facility status
- Change protection requirements

## Effects of Discontinuation

### Original Signal
- Marked as inactive (active = false)
- Still exists in database for audit trail
- No longer appears in active signal queries
- Blockchain record remains immutable

### Discontinuation Signal
- Creates new blockchain transaction
- References the original signal
- Publicly visible discontinuation record
- Permanent audit trail of the retraction

## Authorization

- Only authorized users can discontinue signals
- Typically restricted to original sender or administrators
- API group permissions may apply for private signals

## Notes

- This operation creates a NEW blockchain transaction for the discontinuation
- The original signal remains in the database but is marked inactive
- Discontinuation is permanent and creates an immutable audit trail
- Transaction fees are deducted for the discontinuation message
- Use `/v1/whiteflag/get_fee_for_discontinue_signal/<int:signal_id>/` first to check fees
- Only WhiteFlag signals (starting with "574631") can be discontinued
- The discontinuation message uses the same message code as the original
- This endpoint requires both WhiteFlag CLI service and Fennel subservice
- Discontinued signals will not appear in active signal queries
- The discontinuation creates a permanent reference link between signals
