# WhiteFlag Send Signal With Annotations

```HTTP
POST /v1/whiteflag/send_signal_with_annotations/
```

Encodes and sends a WhiteFlag signal to the blockchain, then automatically creates an annotation message (message code "F") that references the original signal. This compound operation enables rich metadata and commentary on WhiteFlag messages.

## Authentication

This endpoint requires authentication. Include your token in the Authorization header:

```
Authorization: Token your_auth_token_here
```

## Prerequisites

- User must have created a blockchain account using `/v1/fennel/create_account/`
- User must have sufficient balance to cover transaction fees for both signals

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
  "recipient_group": "string",
  "annotation_text": "string",
  "annotation_mime_type": "string"
}
```

### Parameters

- **signal_body** (object, required): WhiteFlag message structure to encode and send
- **recipient_group** (string, optional): API group name for private messaging
- **annotation_text** (string, required): Text content for the annotation message
- **annotation_mime_type** (string, required): MIME type of the annotation content

## Response

### Success Response (200 OK)

```json
{
  "original_signal": {
    "hash": "0x3efb4e0cfa83122b242634254c1920a769d615dfcc4c670bb53eb6f12843c3ae",
    "signal_id": 42,
    "synced": true,
    "encoded_signal": "574631000000000000000000000000000000000000000000000000000000000000000000",
    "blockNumber": 258844,
    "blockHash": "0x1234567890abcdef...",
    "extrinsicIndex": 1,
    "executionSuccess": true
  },
  "annotation_signal": {
    "hash": "0x4f5c6d7e8f9a0b1c2d3e4f5a6b7c8d9e0f1a2b3c4d5e6f7a8b9c0d1e2f3a4b5c",
    "signal_id": 43,
    "synced": true,
    "encoded_signal": "57463100004600000000000000000000000000000000000000000000000000000000000",
    "blockNumber": 258845,
    "blockHash": "0xabcdef1234567890...",
    "extrinsicIndex": 1,
    "executionSuccess": true
  },
  "balance": "999000000000000"
}
```

**Response Fields:**

**Original Signal:**
- `hash` (string): Transaction hash of the original signal
- `signal_id` (integer): Database ID of the original signal
- `synced` (boolean): Whether the signal was successfully sent to blockchain
- `encoded_signal` (string): The WhiteFlag-encoded signal content (binary hex format)
- `blockNumber` (integer): Block number where transaction was included *(Available since Oct 10, 2025)*
- `blockHash` (string): Hash of the block containing the transaction *(Available since Oct 10, 2025)*
- `extrinsicIndex` (integer): Position within the block *(Available since Oct 10, 2025)*
- `executionSuccess` (boolean): Whether the transaction executed successfully *(Available since Oct 10, 2025)*

**Annotation Signal:**
- `hash` (string): Transaction hash of the annotation
- `signal_id` (integer): Database ID of the annotation signal
- `synced` (boolean): Whether the annotation was successfully sent to blockchain
- `encoded_signal` (string): The WhiteFlag-encoded annotation content (binary hex format)
- `blockNumber` (integer): Block number where annotation was included *(Available since Oct 10, 2025)*
- `blockHash` (string): Hash of the block containing the annotation *(Available since Oct 10, 2025)*
- `extrinsicIndex` (integer): Position within the block *(Available since Oct 10, 2025)*
- `executionSuccess` (boolean): Whether the annotation transaction executed successfully *(Available since Oct 10, 2025)*

**balance** (string): User's remaining balance after both transactions (in femtoFNL)

> **Note**: The blockchain indexing fields are automatically captured for all signals sent after October 10, 2025. This enables direct verification of both the signal and annotation on the blockchain without additional queries.

> **Timeout Update**: As of October 12, 2025, the API timeout has been increased from 15 seconds to 30 seconds to accommodate blockchain finalization time (typically 20-25 seconds for both transactions).

### Error Response (400 Bad Request)

```json
{
  "message": "specified recipient group does not exist"
}
```

```json
{
  "signal_response": {
    "step": "signal_encode",
    "error": "Invalid WhiteFlag message format"
  }
}
```

```json
{
  "error": "insufficient balance for both signals",
  "balance": "1000000000000",
  "total_fees": "1000000000000",
  "original_signal_id": 42,
  "annotation_signal_id": null,
  "synced": false
}
```

## Example Usage

```bash
# Send emergency signal with annotation
curl -X POST https://fennel.network/api/v1/whiteflag/send_signal_with_annotations/ \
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
    },
    "annotation_text": "Major earthquake detected. Immediate evacuation required for downtown area.",
    "annotation_mime_type": "text/plain"
  }'

# Send protected area signal with detailed annotation
curl -X POST https://fennel.network/api/v1/whiteflag/send_signal_with_annotations/ \
  -H "Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b" \
  -H "Content-Type: application/json" \
  -d '{
    "signal_body": {
      "prefix": "WF",
      "version": "1",
      "encryptionIndicator": "0",
      "duressIndicator": "0",
      "messageCode": "P",
      "referenceIndicator": "0",
      "referencedMessage": "0000000000000000000000000000000000000000000000000000000000000000",
      "subjectCode": "01",
      "datetime": "2025-09-26T12:00:00Z",
      "duration": "P30D",
      "objectType": "01",
      "objectLatitude": "+31.7683",
      "objectLongitude": "+35.2137"
    },
    "annotation_text": "Hospital complex - protected under Geneva Convention. No military operations permitted.",
    "annotation_mime_type": "text/plain",
    "recipient_group": "humanitarian_org"
  }'

# Send with structured annotation
curl -X POST https://fennel.network/api/v1/whiteflag/send_signal_with_annotations/ \
  -H "Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b" \
  -H "Content-Type: application/json" \
  -d '{
    "signal_body": {
      "prefix": "WF",
      "version": "1",
      "encryptionIndicator": "0",
      "duressIndicator": "0",
      "messageCode": "I",
      "referenceIndicator": "0",
      "referencedMessage": "0000000000000000000000000000000000000000000000000000000000000000",
      "subjectCode": "30",
      "datetime": "2025-09-26T12:00:00Z",
      "objectType": "01",
      "objectLatitude": "+40.7128",
      "objectLongitude": "-074.0060"
    },
    "annotation_text": "{\"capacity\": 500, \"resources\": [\"medical\", \"food\", \"shelter\"], \"contact\": \"emergency@example.org\"}",
    "annotation_mime_type": "application/json"
  }'
```

## Processing Flow

1. **Validation**: Validates signal_body structure and parameters
2. **Original Signal Processing**:
   - Encodes the WhiteFlag message
   - Creates Signal database record
   - Sends to blockchain
3. **Annotation Signal Creation**:
   - Creates annotation message (code "F") referencing the original
   - Includes annotation_text and annotation_mime_type
   - Sends annotation to blockchain
4. **Response**: Returns details for both signals and updated balance

## Annotation Message Structure

The automatically created annotation message includes:
- **messageCode**: "F" (Free text/annotation)
- **referenceIndicator**: "1" (References the original signal)
- **referencedMessage**: Hash of the original signal
- **text**: The provided annotation_text
- **mimeType**: The provided annotation_mime_type

## MIME Types

Common MIME types for annotations:
- **text/plain**: Simple text annotations
- **text/html**: HTML-formatted content
- **application/json**: Structured JSON data
- **text/markdown**: Markdown-formatted text
- **application/xml**: XML structured data

## Use Cases

### Emergency Response
- Send emergency signals with detailed response instructions
- Provide context and guidance for emergency situations
- Include contact information and coordination details

### Infrastructure Documentation
- Document facility capabilities and resources
- Provide operational status and contact information
- Include technical specifications and requirements

### Protected Area Declarations
- Declare protected zones with legal justification
- Reference international law and conventions
- Provide detailed protection requirements

### Mission Coordination
- Send operational updates with detailed context
- Include logistics and coordination information
- Provide status reports with structured data

## Error Handling

### Encoding Errors
- Invalid WhiteFlag message structure in signal_body
- Missing required fields for specific message codes

### Blockchain Errors
- Insufficient balance for both signals (original + annotation)
- Network connectivity issues
- Subservice unavailability

### Group Errors
- Recipient group doesn't exist
- User not authorized for private group operations

## Notes

- This operation creates TWO blockchain transactions (original + annotation)
- Total transaction fees are deducted for both signals
- If balance is insufficient for both, the original signal may be saved as unsynced
- Annotation messages always reference the original signal's hash
- Both signals share the same recipient_group visibility settings
- Requires both WhiteFlag CLI service and Fennel subservice to be operational
- Use `/v1/whiteflag/get_fee_for_send_signal_with_annotations/` first to check total fees
- Annotations provide rich metadata without modifying the original signal structure
