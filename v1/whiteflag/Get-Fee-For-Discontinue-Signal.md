# WhiteFlag Get Fee For Discontinue Signal

```HTTP
POST /v1/whiteflag/get_fee_for_discontinue_signal/<int:signal_id>/
```

Calculates the blockchain transaction fee required to discontinue (retract) a previously sent WhiteFlag signal. This endpoint helps users determine the cost of sending a discontinuation message before committing to the operation.

## Authentication

This endpoint requires authentication. Include your token in the Authorization header:

```
Authorization: Token your_auth_token_here
```

## Prerequisites

- User must have created a blockchain account using `/v1/fennel/create_account/`
- The signal being discontinued must exist and be decodable

## URL Parameters

- **signal_id** (integer, required): The ID of the signal to discontinue

## Request Body

This endpoint does not require a request body.

## Response

### Success Response (200 OK)

```json
{
  "signal_response": {
    "fee": "750000000000",
    "encoded_signal": "57463100000040000000000000000000000000000000000000000000000000000000000"
  },
  "balance": "1000000000000"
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
  "signal_response": {
    "error": "could not calculate fee",
    "details": "subservice unavailable"
  },
  "balance": "1000000000000"
}
```

### Error Response (404 Not Found)

Returns 404 if the signal ID does not exist.

## Example Usage

```bash
# Get fee for discontinuing signal ID 42
curl -X POST https://fennel.network/api/v1/whiteflag/get_fee_for_discontinue_signal/42/ \
  -H "Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b" \
  -H "Content-Type: application/json"

# Get fee for discontinuing emergency signal
curl -X POST https://fennel.network/api/v1/whiteflag/get_fee_for_discontinue_signal/123/ \
  -H "Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b" \
  -H "Content-Type: application/json"
```

## Response Structure

### signal_response
Contains the fee calculation result:
- **fee**: Transaction fee in smallest units (planck)
- **encoded_signal**: The encoded discontinuation message

### balance
Current account balance in smallest units

## Discontinuation Message Structure

The discontinuation message that gets fee-calculated includes:
- **prefix**: "WF"
- **version**: "1" 
- **encryptionIndicator**: "0" (discontinuation messages are typically unencrypted)
- **duressIndicator**: "0" (copied from original)
- **messageCode**: Same as the original signal being discontinued
- **text**: Same text content as the original signal
- **referenceIndicator**: "4" (Discontinuation reference)
- **referencedMessage**: Transaction hash of the original signal

## Fee Calculation Process

1. **Signal Retrieval**: Fetches the original signal from the database
2. **Decoding**: Decodes the original WhiteFlag message to extract structure
3. **Discontinuation Creation**: Creates discontinuation message with referenceIndicator "4"
4. **Encoding**: Encodes the discontinuation message
5. **Fee Calculation**: Calculates blockchain transaction fee
6. **Response**: Returns fee and encoded discontinuation message

## Use Cases

### Emergency Response Updates
- Calculate cost of updating emergency status
- Plan budget for signal corrections
- Determine fees for status changes

### Operational Changes
- Cost planning for mission updates
- Budget for infrastructure status changes
- Fee estimation for protection area modifications

### Error Correction
- Calculate cost of correcting mistaken signals
- Plan for signal retractions
- Budget for operational corrections

## Fee Factors

Discontinuation fees are influenced by:
- **Original Message Size**: Larger original messages create larger discontinuation messages
- **Network Conditions**: Dynamic fee calculation based on blockchain state
- **Message Complexity**: More fields in original signal affect discontinuation size

## Notes

- Fee is calculated dynamically based on current blockchain conditions
- Fee amount is returned in smallest units (planck): 1 FNL = 1,000,000,000,000 planck
- The encoded_signal shows the exact discontinuation message that would be sent
- Use this endpoint before calling `/v1/whiteflag/discontinue_signal/<int:signal_id>/`
- Only WhiteFlag signals (starting with "574631") can be discontinued
- The original signal must be successfully decodable
- Discontinuation messages always use referenceIndicator "4"
- This endpoint requires both WhiteFlag CLI service and Fennel subservice
- The fee calculation is recorded in the transaction history for analytics
- Only the original sender or authorized users can discontinue signals
