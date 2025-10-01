# WhiteFlag Decode List

```HTTP
POST /v1/whiteflag/decode_list/
```

Decodes multiple WhiteFlag protocol messages in a batch operation. This endpoint retrieves signals from the database by their IDs and decodes any that are WhiteFlag-encoded messages, providing efficient bulk decoding capabilities.

## Authentication

This endpoint requires authentication. Include your token in the Authorization header:

```
Authorization: Token your_auth_token_here
```

## Request Body

```json
{
  "signals": [1, 2, 3, 4, 5],
  "sender_group": "string"
}
```

### Parameters

- **signals** (array of integers, required): List of signal IDs to decode
- **sender_group** (string, optional): API group name of sender for encrypted message decoding

## Response

### Success Response (200 OK)

```json
{
  "decoded_signals": [
    {
      "signal_id": 1,
      "original_text": "574631000000000000000000000000000000000000000000000000000000000000000000",
      "decoded": {
        "prefix": "WF",
        "version": "1",
        "encryptionIndicator": "0",
        "duressIndicator": "0",
        "messageCode": "T",
        "referenceIndicator": "0",
        "referencedMessage": "0000000000000000000000000000000000000000000000000000000000000000"
      }
    },
    {
      "signal_id": 2,
      "original_text": "574631000041000000000000000000000000000000000000000000000000000000000000",
      "decoded": {
        "prefix": "WF",
        "version": "1",
        "encryptionIndicator": "0",
        "duressIndicator": "0",
        "messageCode": "A",
        "referenceIndicator": "0",
        "referencedMessage": "0000000000000000000000000000000000000000000000000000000000000000",
        "verificationMethod": "1",
        "verificationData": "https://example.org/auth"
      }
    }
  ],
  "skipped_signals": [3, 4],
  "error_signals": [5]
}
```

### Error Response (400 Bad Request)

```json
{
  "message": "No signals found for the given list"
}
```

## Example Usage

```bash
# Decode multiple WhiteFlag signals
curl -X POST https://fennel.network/api/v1/whiteflag/decode_list/ \
  -H "Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b" \
  -H "Content-Type: application/json" \
  -d '{
    "signals": [1, 2, 3, 4, 5]
  }'

# Decode with sender group for encrypted messages
curl -X POST https://fennel.network/api/v1/whiteflag/decode_list/ \
  -H "Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b" \
  -H "Content-Type: application/json" \
  -d '{
    "signals": [10, 11, 12],
    "sender_group": "humanitarian_org"
  }'
```

## Response Structure

### decoded_signals
Array of successfully decoded WhiteFlag messages containing:
- **signal_id**: Original database signal ID
- **original_text**: Raw encoded WhiteFlag message
- **decoded**: Parsed WhiteFlag message structure

### skipped_signals  
Array of signal IDs that were found but are not WhiteFlag messages (don't start with "574631")

### error_signals
Array of signal IDs that encountered decoding errors or were not found

## Processing Logic

1. **Signal Retrieval**: Fetches signals from database by provided IDs
2. **WhiteFlag Filtering**: Only processes signals starting with "574631" (WhiteFlag prefix)
3. **Batch Decoding**: Decodes each qualifying signal using the WhiteFlag protocol
4. **Error Handling**: Categorizes results into decoded, skipped, and error groups

## Use Cases

### Bulk Message Processing
- Decode multiple received WhiteFlag messages efficiently
- Process message queues or batches
- Analyze collections of WhiteFlag communications

### Message Analysis
- Extract structured data from multiple encoded messages
- Compare message types and content across signals
- Generate reports from WhiteFlag message collections

### Encrypted Message Handling
- Decode encrypted messages from known senders
- Process private communications within API groups
- Handle mixed encrypted/unencrypted message batches

## Notes

- Only signals starting with "574631" (WhiteFlag protocol identifier) are processed
- Non-WhiteFlag signals are returned in the `skipped_signals` array
- Requires authentication to access user's visible signals
- The `sender_group` parameter enables decryption of encrypted messages
- Processing stops gracefully if no qualifying signals are found
- Large batches may take longer to process due to individual decoding operations
- This endpoint requires the WhiteFlag CLI service to be operational
- Signals must be visible to the authenticated user based on API group permissions
