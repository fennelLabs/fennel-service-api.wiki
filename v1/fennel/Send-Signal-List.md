# Send Signal List

```HTTP
POST /v1/fennel/send_signal_list/
```

Sends multiple signals to the blockchain in a single request. This endpoint allows users to send a batch of signals efficiently, with each signal being processed individually and results reported for each one.

## Authentication

This endpoint requires authentication.

**Authentication Type**: Token Authentication  
**Required**: Valid user token  
**User Requirements**: User must be authenticated, have a valid account, and have a mnemonic created

## Request Body

```json
{
  "signals": [
    {
      "signal": "This is the first signal message",
      "recipient_group": "group1"
    },
    {
      "signal": "This is the second signal message",
      "recipient_group": null
    },
    {
      "signal": "This is the third signal message"
    }
  ]
}
```

**Request Fields:**
- `signals` (array, required): Array of signal objects to send

### Signal Object Fields
- `signal` (string, required): The signal message content
- `recipient_group` (string, optional): The API group name that can view this signal

### Field Constraints
- **Signals**: Must be an array of signal objects
- **Signal Content**: Each signal must contain a valid message string
- **Recipient Group**: Optional API group name for signal visibility control
- **Array Size**: The signals array should not be empty

## Response

### Success Response (200 OK)

```json
[
  {
    "signal": {
      "signal": "This is the first signal message",
      "recipient_group": "group1"
    },
    "success": true,
    "message": {
      "hash": "0x1234567890abcdef...",
      "balance": 48500,
      "signal_id": 123,
      "synced": true
    }
  },
  {
    "signal": {
      "signal": "This is the second signal message",
      "recipient_group": null
    },
    "success": true,
    "message": {
      "hash": "0xabcdef1234567890...",
      "balance": 47000,
      "signal_id": 124,
      "synced": true
    }
  },
  {
    "signal": {
      "signal": "This is the third signal message"
    },
    "success": false,
    "message": {
      "error": "insufficient balance",
      "balance": 47000,
      "fee": 5000,
      "signal_id": 125,
      "synced": false,
      "signal": "saved as unsynced. call /v1/fennel/sync_signal to complete the transaction"
    }
  }
]
```

**Response Fields:**
- `signal` (object): The original signal object sent
- `success` (boolean): Whether the signal was successfully sent
- `message` (object): Detailed response from the send operation
  - `hash` (string): Blockchain transaction hash (if successful)
  - `balance` (integer): Current account balance after the operation
  - `signal_id` (integer): Unique identifier of the created signal
  - `synced` (boolean): Whether the signal was synced to the blockchain
  - `error` (string): Error message (if failed)
  - `fee` (integer): Required fee for the signal (if failed due to insufficient balance)

### Error Response (401 Unauthorized)

```json
{
  "detail": "Authentication credentials were not provided."
}
```

**Error Conditions:**
- Missing or invalid authentication token
- Expired authentication token
- User account not found or disabled

### Error Response (400 Bad Request)

```json
{
  "signals": ["This field is required."]
}
```

**Error Conditions:**
- Missing signals array in request body
- Invalid signal format
- Signal validation errors

## Example Usage

### Send Multiple Signals

```bash
curl -X POST "https://fennel.network/api/v1/fennel/send_signal_list/" \
  -H "Authorization: Token your_auth_token_here" \
  -H "Content-Type: application/json" \
  -d '{
    "signals": [
      {
        "signal": "Emergency alert: System maintenance required",
        "recipient_group": "admin_group"
      },
      {
        "signal": "Status update: All systems operational"
      },
      {
        "signal": "Notification: New user registration",
        "recipient_group": "user_group"
      }
    ]
  }'
```

### Success Response Example

```json
[
  {
    "signal": {
      "signal": "Emergency alert: System maintenance required",
      "recipient_group": "admin_group"
    },
    "success": true,
    "message": {
      "hash": "0x1234567890abcdef...",
      "balance": 48500,
      "signal_id": 123,
      "synced": true
    }
  },
  {
    "signal": {
      "signal": "Status update: All systems operational"
    },
    "success": true,
    "message": {
      "hash": "0xabcdef1234567890...",
      "balance": 47000,
      "signal_id": 124,
      "synced": true
    }
  },
  {
    "signal": {
      "signal": "Notification: New user registration",
      "recipient_group": "user_group"
    },
    "success": true,
    "message": {
      "hash": "0x9876543210fedcba...",
      "balance": 45500,
      "signal_id": 125,
      "synced": true
    }
  }
]
```

## Processing Flow

1. **Authentication Validation**: Verifies the provided authentication token
2. **User Identification**: Identifies the authenticated user
3. **Mnemonic Validation**: Ensures user has a mnemonic created
4. **Request Validation**: Validates the signals array using SignalTextSerializer
5. **Signal Processing**: Processes each signal individually
6. **Signal Creation**: Creates Signal objects in the database
7. **Signal Sending**: Attempts to send each signal to the blockchain
8. **Response**: Returns detailed results for each signal

## Signal Processing

### Individual Signal Processing
For each signal in the list:
1. **Signal Validation**: Validates the signal using the signal form
2. **Signal Creation**: Creates a Signal object in the database
3. **Recipient Group Assignment**: Assigns recipient group if specified
4. **Signal Sending**: Attempts to send the signal to the blockchain
5. **Result Compilation**: Compiles success/failure status and response data

### Signal Creation Process
- **Database Storage**: Each signal is stored in the database before sending
- **Signal ID Assignment**: Each signal receives a unique identifier
- **Recipient Group Handling**: Recipient groups are assigned if specified
- **Sender Assignment**: The authenticated user is assigned as the sender

### Blockchain Integration
- **Fee Calculation**: Fees are calculated for each signal
- **Balance Checking**: Account balance is checked before sending
- **Transaction Submission**: Signals are submitted to the blockchain
- **Hash Recording**: Transaction hashes are recorded for successful sends

## Use Cases

### Batch Operations
- **Bulk Messaging**: Send multiple messages efficiently
- **Notification Systems**: Send notifications to multiple recipients
- **Status Updates**: Send multiple status updates simultaneously

### Emergency Communications
- **Alert Systems**: Send emergency alerts to multiple groups
- **Crisis Management**: Coordinate crisis communications
- **System Notifications**: Notify multiple groups of system events

### Data Synchronization
- **Batch Updates**: Send multiple data updates
- **Synchronization**: Synchronize data across multiple systems
- **Event Broadcasting**: Broadcast events to multiple recipients

## Error Handling

### Common Error Scenarios

#### Missing Signals Array
```json
{
  "signals": ["This field is required."]
}
```
**Resolution**: Provide a signals array in the request body

#### Invalid Signal Format
```json
[
  {
    "signal": {
      "signal": "Valid signal"
    },
    "success": true,
    "message": {
      "hash": "0x1234567890abcdef...",
      "balance": 48500,
      "signal_id": 123,
      "synced": true
    }
  },
  {
    "signal": {
      "signal": "Invalid signal"
    },
    "success": false,
    "message": {
      "signal": ["This field is required."]
    }
  }
]
```
**Resolution**: Ensure all signals are properly formatted

#### Insufficient Balance
```json
[
  {
    "signal": {
      "signal": "Expensive signal"
    },
    "success": false,
    "message": {
      "error": "insufficient balance",
      "balance": 100,
      "fee": 1000,
      "signal_id": 125,
      "synced": false,
      "signal": "saved as unsynced. call /v1/fennel/sync_signal to complete the transaction"
    }
  }
]
```
**Resolution**: Ensure sufficient balance for all signals

## Integration Notes

### SignalTextSerializer
The endpoint uses `SignalTextSerializer` for request validation:
- **Array Validation**: Validates the signals array structure
- **Object Validation**: Ensures each signal object is properly formatted
- **Error Reporting**: Provides detailed validation error messages

### Signal Form Integration
- **Content Validation**: Validates signal content and recipient groups
- **Group Validation**: Ensures recipient groups exist if specified
- **Error Handling**: Provides detailed validation error messages

### Response Format
- **Detailed Results**: Each signal's processing result is included
- **Error Isolation**: Individual signal failures don't affect other signals
- **Complete Information**: Full signal objects and processing results are returned

## Security Considerations

### Authentication & Authorization
- **Token Authentication**: All requests must include valid authentication
- **Mnemonic Requirement**: User must have a mnemonic created
- **User Validation**: Only authenticated users can send signals

### Data Protection
- **Signal Content**: Signal content is stored securely in the database
- **Group Permissions**: Recipient group permissions are enforced
- **Transaction Security**: All blockchain transactions are secure

## Best Practices

### Signal Preparation
- **Content Validation**: Validate signal content before sending
- **Group Verification**: Ensure recipient groups exist
- **Batch Planning**: Plan signal batches for optimal efficiency

### Error Handling
- **Partial Success**: Handle cases where some signals fail
- **Balance Management**: Monitor balance to avoid insufficient funds
- **Retry Logic**: Implement retry logic for failed signals

### Performance
- **Batch Size**: Use reasonable batch sizes for optimal performance
- **Rate Limiting**: Implement rate limiting for high-volume usage
- **Monitoring**: Monitor signal sending performance and success rates

## Comparison with Other Endpoints

| **Aspect** | **Send Signal List** | **Send New Signal** | **Get Fee for Send Signal List** |
|------------|---------------------|-------------------|----------------------------------|
| **Purpose** | Send multiple signals | Send single signal | Calculate fees for multiple signals |
| **Input** | Array of signals | Single signal | Array of signals |
| **Output** | Send results for each signal | Single send result | Fee breakdown for each signal |
| **Use Case** | Batch signal sending | Single signal sending | Batch fee calculation |

## Notes

- This endpoint sends multiple signals to the blockchain in a single request
- Each signal is processed individually, allowing for partial success scenarios
- Failed signals are saved as unsynced and can be retried using the sync_signal endpoint
- The endpoint requires a mnemonic to be created for the user
- Recipient groups are optional and control signal visibility
- All signals are stored in the database before attempting to send to the blockchain
- Individual signal failures don't prevent other signals from being processed
- The response includes detailed information for each signal's processing result
- Consider using the get_fee_for_send_signal_list endpoint before sending large batches
- Unsynced signals can be retried using the sync_signal endpoint with the signal ID
