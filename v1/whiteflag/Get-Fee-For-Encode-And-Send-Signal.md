# WhiteFlag Get Fee For Encode And Send Signal

```HTTP
POST /v1/whiteflag/get_fee_for_encode_and_send_signal/
```

Calculates the blockchain transaction fee required to encode and send a WhiteFlag signal. This endpoint helps users determine if they have sufficient balance before attempting the encode and send operation.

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
  "signal_body": {
    "prefix": "WF",
    "version": "1",
    "encryptionIndicator": "0",
    "duressIndicator": "0",
    "messageCode": "string",
    "referenceIndicator": "0",
    "referencedMessage": "0000000000000000000000000000000000000000000000000000000000000000"
  },
  "recipient_group": "string"
}
```

### Parameters

- **signal_body** (object, required): WhiteFlag message structure to encode
- **recipient_group** (string, optional): API group name for private messaging

## Response

### Success Response (200 OK)

```json
{
  "signal_response": {
    "fee": "500000000000",
    "encoded_signal": "574631000000000000000000000000000000000000000000000000000000000000000000"
  },
  "balance": "1000000000000"
}
```

### Error Response (400 Bad Request)

```json
{
  "signal_response": {
    "error": "Invalid WhiteFlag message format",
    "details": "Missing required field: messageCode"
  },
  "balance": "1000000000000"
}
```

```json
{
  "message": "could not get fees"
}
```

## Example Usage

```bash
# Get fee for test message
curl -X POST https://fennel.network/api/v1/whiteflag/get_fee_for_encode_and_send_signal/ \
  -H "Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b" \
  -H "Content-Type: application/json" \
  -d '{
    "signal_body": {
      "prefix": "WF",
      "version": "1",
      "encryptionIndicator": "0",
      "duressIndicator": "0",
      "messageCode": "T",
      "referenceIndicator": "0",
      "referencedMessage": "0000000000000000000000000000000000000000000000000000000000000000"
    }
  }'

# Get fee for emergency signal
curl -X POST https://fennel.network/api/v1/whiteflag/get_fee_for_encode_and_send_signal/ \
  -H "Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b" \
  -H "Content-Type: application/json" \
  -d '{
    "signal_body": {
      "prefix": "WF",
      "version": "1",
      "encryptionIndicator": "0",
      "duressIndicator": "0",
      "messageCode": "E",
      "referenceIndicator": "0",
      "referencedMessage": "0000000000000000000000000000000000000000000000000000000000000000",
      "subjectCode": "52",
      "datetime": "2025-09-26T12:00:00Z",
      "duration": "P1D",
      "objectType": "01",
      "objectLatitude": "+40.7128",
      "objectLongitude": "-074.0060"
    }
  }'

# Get fee for encrypted message
curl -X POST https://fennel.network/api/v1/whiteflag/get_fee_for_encode_and_send_signal/ \
  -H "Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b" \
  -H "Content-Type: application/json" \
  -d '{
    "signal_body": {
      "prefix": "WF",
      "version": "1",
      "encryptionIndicator": "1",
      "duressIndicator": "0",
      "messageCode": "M",
      "referenceIndicator": "0",
      "referencedMessage": "0000000000000000000000000000000000000000000000000000000000000000",
      "subjectCode": "10",
      "datetime": "2025-09-26T12:00:00Z"
    },
    "recipient_group": "humanitarian_org"
  }'
```

## Response Structure

### signal_response
Contains the fee calculation result:
- **fee**: Transaction fee in smallest units (planck)
- **encoded_signal**: The encoded WhiteFlag message (for reference)

### balance
Current account balance in smallest units

## Fee Calculation Process

1. **Message Encoding**: Encodes the WhiteFlag message to determine final size
2. **Fee Calculation**: Calculates blockchain transaction fee based on encoded message size
3. **Balance Check**: Retrieves current account balance
4. **Response**: Returns fee, encoded message, and balance information

## Use Cases

### Pre-Transaction Planning
- Check if balance is sufficient before sending signals
- Compare fees for different message types
- Plan batch operations within budget constraints

### Cost Analysis
- Analyze transaction costs for different WhiteFlag message types
- Compare encrypted vs unencrypted message fees
- Understand fee implications of message complexity

### Budget Management
- Ensure sufficient balance for critical communications
- Plan fee allocation for emergency response operations
- Optimize message structure for cost efficiency

## Fee Factors

Transaction fees are influenced by:
- **Message Size**: Larger encoded messages cost more
- **Network Congestion**: Higher fees during peak usage
- **Message Complexity**: More fields increase encoding size
- **Encryption**: Encrypted messages may have different fee structures

## Notes

- Fee is calculated dynamically based on current blockchain conditions
- Fee amount is returned in smallest units (planck): 1 FNL = 1,000,000,000,000 planck
- The encoded_signal is provided for verification and reference
- Use this endpoint before calling `/v1/whiteflag/encode_and_send_signal/`
- Fee calculation includes the WhiteFlag encoding process
- This endpoint requires both WhiteFlag CLI service and Fennel subservice
- The fee calculation is recorded in the transaction history for analytics
- Encrypted messages require valid recipient_group for accurate fee calculation
