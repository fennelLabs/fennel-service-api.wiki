# WhiteFlag Get Fee For Send Signal With Annotations

```HTTP
POST /v1/whiteflag/get_fee_for_send_signal_with_annotations/
```

Calculates the total blockchain transaction fees required to send a WhiteFlag signal with annotations. This endpoint calculates fees for both the original signal and the annotation message that references it.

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
  "recipient_group": "string",
  "annotation_text": "string",
  "annotation_mime_type": "string"
}
```

### Parameters

- **signal_body** (object, required): WhiteFlag message structure to encode
- **recipient_group** (string, optional): API group name for private messaging
- **annotation_text** (string, required): Text content for the annotation message
- **annotation_mime_type** (string, required): MIME type of the annotation content

## Response

### Success Response (200 OK)

```json
{
  "original_signal": {
    "fee": "500000000000",
    "encoded_signal": "574631000000000000000000000000000000000000000000000000000000000000000000"
  },
  "annotation_signal": {
    "fee": "750000000000",
    "encoded_signal": "57463100004600000000000000000000000000000000000000000000000000000000000"
  },
  "total_fee": "1250000000000",
  "balance": "2000000000000"
}
```

### Error Response (400 Bad Request)

```json
{
  "original_signal": {
    "error": "Invalid WhiteFlag message format",
    "details": "Missing required field: messageCode"
  },
  "balance": "1000000000000"
}
```

```json
{
  "message": "could not get fees for annotation signal"
}
```

## Example Usage

```bash
# Get fees for emergency signal with annotation
curl -X POST https://fennel.network/api/v1/whiteflag/get_fee_for_send_signal_with_annotations/ \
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

# Get fees for protected area with JSON annotation
curl -X POST https://fennel.network/api/v1/whiteflag/get_fee_for_send_signal_with_annotations/ \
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
    "annotation_text": "{\"protection_type\": \"medical\", \"legal_basis\": \"Geneva Convention IV\", \"contact\": \"legal@hospital.org\"}",
    "annotation_mime_type": "application/json",
    "recipient_group": "humanitarian_org"
  }'
```

## Response Structure

### original_signal
Fee information for the main WhiteFlag message:
- **fee**: Transaction fee for the original signal
- **encoded_signal**: Encoded original WhiteFlag message

### annotation_signal  
Fee information for the annotation message:
- **fee**: Transaction fee for the annotation signal
- **encoded_signal**: Encoded annotation message (message code "F")

### total_fee
Sum of both transaction fees (original + annotation)

### balance
Current account balance in smallest units

## Fee Calculation Process

1. **Original Signal Processing**:
   - Encodes the WhiteFlag message from signal_body
   - Calculates transaction fee based on encoded size

2. **Annotation Signal Processing**:
   - Creates annotation message (code "F") with provided text and MIME type
   - Encodes the annotation message
   - Calculates transaction fee for annotation

3. **Total Calculation**:
   - Sums both fees for total cost
   - Retrieves current balance
   - Returns comprehensive fee breakdown

## Annotation Message Structure

The annotation message that gets fee-calculated includes:
- **messageCode**: "F" (Free text/annotation)
- **referenceIndicator**: "1" (Will reference the original signal)
- **text**: The provided annotation_text
- **mimeType**: The provided annotation_mime_type

## Use Cases

### Budget Planning
- Determine total cost for annotated signals before sending
- Compare costs of different annotation lengths and types
- Plan emergency response communications within budget

### Cost Optimization
- Analyze fee impact of different annotation MIME types
- Optimize annotation text length for cost efficiency
- Compare annotated vs non-annotated signal costs

### Financial Management
- Ensure sufficient balance for both signals
- Plan batch annotated operations
- Understand cost implications of detailed annotations

## Fee Factors

Total fees are influenced by:
- **Original Message Complexity**: More fields increase encoding size
- **Annotation Length**: Longer annotations cost more
- **MIME Type**: Different types may affect encoding
- **Network Conditions**: Dynamic fee calculation based on blockchain state
- **Encryption**: Encrypted messages may have different fee structures

## Notes

- This endpoint calculates fees for TWO blockchain transactions
- Total fee is the sum of original signal fee + annotation signal fee
- All fees are returned in smallest units (planck): 1 FNL = 1,000,000,000,000 planck
- Use this endpoint before calling `/v1/whiteflag/send_signal_with_annotations/`
- Encoded signals are provided for verification and reference
- Fee calculations include the complete WhiteFlag encoding process
- This endpoint requires both WhiteFlag CLI service and Fennel subservice
- Both fee calculations are recorded in the transaction history
- Ensure balance covers total_fee before attempting the actual send operation
