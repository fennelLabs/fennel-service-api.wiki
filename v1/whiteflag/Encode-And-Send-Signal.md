# WhiteFlag Encode And Send Signal

```HTTP
POST /v1/whiteflag/encode_and_send_signal/
```

Encodes a WhiteFlag protocol message and immediately sends it to the Fennel blockchain. This compound operation combines message encoding with blockchain transmission, providing a streamlined workflow for WhiteFlag communications.

## Authentication

This endpoint requires authentication. Include your token in the Authorization header:

```
Authorization: Token your_auth_token_here
```

## Prerequisites

- User must have created a blockchain account using `/v1/fennel/create_account/`
- User must have sufficient balance to cover transaction fees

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
- **recipient_group** (string, optional): API group name for private messaging and encryption

## Response

### Success Response (200 OK)

```json
{
  "hash": "0x3efb4e0cfa83122b242634254c1920a769d615dfcc4c670bb53eb6f12843c3ae",
  "balance": "999500000000000",
  "signal_id": 42,
  "synced": true,
  "encoded_signal": "574631000000000000000000000000000000000000000000000000000000000000000000"
}
```

### Error Response (400 Bad Request)

```json
{
  "message": "specified recipient group does not exist"
}
```

```json
{
  "error": "insufficient balance",
  "balance": "1000000000000",
  "fee": "500000000000",
  "signal_id": 42,
  "synced": false,
  "signal": "saved as unsynced. call /v1/fennel/sync_signal to complete the transaction"
}
```

```json
{
  "step": "signal_encode",
  "error": "Invalid WhiteFlag message format"
}
```

## Example Usage

```bash
# Encode and send a test message
curl -X POST https://fennel.network/api/v1/whiteflag/encode_and_send_signal/ \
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

# Encode and send emergency signal
curl -X POST https://fennel.network/api/v1/whiteflag/encode_and_send_signal/ \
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

# Encode and send encrypted message to private group
curl -X POST https://fennel.network/api/v1/whiteflag/encode_and_send_signal/ \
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

## Processing Flow

1. **Validation**: Validates the signal_body structure and recipient_group
2. **Encoding**: Encodes the WhiteFlag message using the protocol standard
3. **Encryption**: If recipient_group specified and encryptionIndicator is "1", encrypts the message
4. **Database Storage**: Creates a Signal record in the database
5. **Blockchain Transmission**: Attempts to send the encoded signal to the blockchain
6. **Response**: Returns transaction details and updated balance

## Error Handling

### Encoding Errors
- Invalid WhiteFlag message structure
- Missing required fields for specific message codes
- Encryption failures

### Blockchain Errors
- Insufficient balance for transaction fees
- Network connectivity issues
- Subservice unavailability

### Group Errors
- Recipient group doesn't exist
- User not authorized for encryption operations

## Private Group Features

When `recipient_group` is specified:
- Message visibility is restricted to the specified API group
- Encrypted messages (encryptionIndicator: "1") are encrypted for the group
- Sender must be a member of an API group for encryption
- Only group members can decrypt and read the message

## Use Cases

### Emergency Communications
- Rapidly encode and broadcast emergency signals
- Send location-based alerts to the blockchain
- Coordinate emergency response activities

### Humanitarian Operations
- Secure communication between humanitarian organizations
- Coordinate aid distribution and logistics
- Share operational status and updates

### Authentication Workflows
- Send authentication messages to establish identity
- Broadcast public key information
- Establish trust relationships

## Notes

- This is a compound operation combining encoding + blockchain sending
- Transaction fees are automatically calculated and deducted
- If balance is insufficient, the signal is saved as "unsynced" for later retry
- The encoded_signal is included in the response for reference
- Requires both WhiteFlag CLI service and Fennel subservice to be operational
- Successfully sent signals are immediately available on the blockchain
- Use `/v1/whiteflag/get_fee_for_encode_and_send_signal/` first to check fees
