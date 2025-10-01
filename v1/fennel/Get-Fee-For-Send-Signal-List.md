# Get Fee for Send Signal List

```HTTP
POST /v1/fennel/get_fee_for_send_signal_list/
```

Calculates the total fee required to send a list of signals to the blockchain. This endpoint allows users to estimate the cost of sending multiple signals before actually sending them, helping with budget planning and transaction management.

## Authentication

This endpoint requires authentication.

**Authentication Type**: Token Authentication  
**Required**: Valid user token  
**User Requirements**: User must be authenticated, have a valid account, and have a mnemonic created

## Request Body

```json
{
  "signals": [
    "This is the first signal message",
    "This is the second signal message",
    "This is the third signal message"
  ]
}
```

**Request Fields:**
- `signals` (array, required): Array of signal messages to calculate fees for

### Field Constraints
- **Signals**: Must be an array of strings, each containing a signal message
- **Message Length**: Each signal message should be within reasonable length limits
- **Array Size**: The signals array should not be empty

## Response

### Success Response (200 OK)

```json
{
  "signals": [
    {
      "signal": "This is the first signal message",
      "success": true,
      "message": {
        "fee": 1000,
        "balance": 50000
      },
      "fee": 1000
    },
    {
      "signal": "This is the second signal message",
      "success": true,
      "message": {
        "fee": 1200,
        "balance": 50000
      },
      "fee": 1200
    },
    {
      "signal": "This is the third signal message",
      "success": false,
      "message": {
        "signal": "This field is required."
      },
      "fee": 0
    }
  ],
  "total_fee": 2200,
  "balance": 50000
}
```

**Response Fields:**
- `signals` (array): Array of signal fee calculation results
  - `signal` (string): The original signal message
  - `success` (boolean): Whether the fee calculation was successful
  - `message` (object): Detailed response from fee calculation
  - `fee` (integer): The calculated fee for this signal
- `total_fee` (integer): Sum of all successful signal fees
- `balance` (integer): Current account balance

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

### Calculate Fees for Multiple Signals

```bash
curl -X POST "https://fennel.network/api/v1/fennel/get_fee_for_send_signal_list/" \
  -H "Authorization: Token your_auth_token_here" \
  -H "Content-Type: application/json" \
  -d '{
    "signals": [
      "Emergency alert: System maintenance required",
      "Status update: All systems operational",
      "Notification: New user registration"
    ]
  }'
```

### Success Response Example

```json
{
  "signals": [
    {
      "signal": "Emergency alert: System maintenance required",
      "success": true,
      "message": {
        "fee": 1500,
        "balance": 50000
      },
      "fee": 1500
    },
    {
      "signal": "Status update: All systems operational",
      "success": true,
      "message": {
        "fee": 1200,
        "balance": 50000
      },
      "fee": 1200
    },
    {
      "signal": "Notification: New user registration",
      "success": true,
      "message": {
        "fee": 1000,
        "balance": 50000
      },
      "fee": 1000
    }
  ],
  "total_fee": 3700,
  "balance": 50000
}
```

## Processing Flow

1. **Authentication Validation**: Verifies the provided authentication token
2. **User Identification**: Identifies the authenticated user
3. **Mnemonic Validation**: Ensures user has a mnemonic created
4. **Request Validation**: Validates the signals array using SignalTextSerializer
5. **Signal Processing**: Processes each signal individually
6. **Fee Calculation**: Calculates fees for each valid signal using record_signal_fee
7. **Balance Check**: Retrieves current account balance
8. **Response**: Returns detailed fee information for all signals

## Fee Calculation Process

### Individual Signal Processing
For each signal in the list:
1. **Signal Validation**: Validates the signal using the signal form
2. **Fee Calculation**: Calls record_signal_fee to calculate the fee
3. **Result Compilation**: Compiles success/failure status and fee information

### Fee Calculation Details
- **Dynamic Fees**: Fees are calculated dynamically based on signal content and blockchain conditions
- **Subservice Integration**: Uses the Fennel subservice for accurate fee calculation
- **Content-based Pricing**: Fees may vary based on signal content length and complexity

### Error Handling
- **Individual Failures**: Failed signal validations don't affect other signals
- **Partial Success**: Some signals may succeed while others fail
- **Detailed Reporting**: Each signal's success/failure status is reported individually

## Use Cases

### Budget Planning
- **Cost Estimation**: Estimate total cost before sending multiple signals
- **Budget Allocation**: Plan budget allocation for signal operations
- **Cost Optimization**: Identify which signals have higher fees

### Transaction Management
- **Batch Operations**: Plan batch signal sending operations
- **Fee Optimization**: Optimize signal content to reduce fees
- **Balance Verification**: Ensure sufficient balance for all signals

### Signal Validation
- **Pre-validation**: Validate signals before sending
- **Error Detection**: Identify problematic signals early
- **Quality Assurance**: Ensure all signals are properly formatted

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
{
  "signals": [
    {
      "signal": "Valid signal",
      "success": true,
      "message": {"fee": 1000, "balance": 50000},
      "fee": 1000
    },
    {
      "signal": "Invalid signal",
      "success": false,
      "message": {"signal": ["This field is required."]},
      "fee": 0
    }
  ],
  "total_fee": 1000,
  "balance": 50000
}
```
**Resolution**: Ensure all signals are properly formatted strings

#### Insufficient Balance
```json
{
  "signals": [
    {
      "signal": "Expensive signal",
      "success": false,
      "message": {"error": "insufficient balance", "balance": 100, "fee": 1000},
      "fee": 1000
    }
  ],
  "total_fee": 1000,
  "balance": 100
}
```
**Resolution**: Ensure sufficient balance for all signals

## Integration Notes

### SignalTextSerializer
The endpoint uses `SignalTextSerializer` for request validation:
- **Array Validation**: Validates the signals array structure
- **Content Validation**: Ensures each signal is a valid string
- **Error Reporting**: Provides detailed validation error messages

### Fee Calculation Integration
- **Subservice Calls**: Uses the Fennel subservice for accurate fee calculation
- **Dynamic Pricing**: Fees are calculated based on current blockchain conditions
- **Balance Integration**: Includes current balance information in responses

### Response Format
- **Detailed Results**: Each signal's processing result is included
- **Aggregate Information**: Total fee and balance are provided
- **Error Isolation**: Individual signal failures don't affect the overall response

## Security Considerations

### Authentication & Authorization
- **Token Authentication**: All requests must include valid authentication
- **Mnemonic Requirement**: User must have a mnemonic created
- **User Validation**: Only authenticated users can calculate fees

### Data Protection
- **Signal Content**: Signal content is processed but not stored
- **Fee Information**: Fee calculations are performed securely
- **Balance Information**: Current balance is included in responses

## Best Practices

### Signal Preparation
- **Content Validation**: Validate signal content before sending
- **Length Optimization**: Optimize signal length to minimize fees
- **Batch Planning**: Plan signal batches for optimal efficiency

### Error Handling
- **Partial Success**: Handle cases where some signals fail
- **Fee Validation**: Validate calculated fees before proceeding
- **Balance Checking**: Always check balance before sending signals

### Performance
- **Batch Size**: Use reasonable batch sizes for optimal performance
- **Fee Caching**: Consider caching fee calculations for repeated signals
- **Rate Limiting**: Implement rate limiting for high-volume usage

## Comparison with Other Endpoints

| **Aspect** | **Get Fee for Send Signal List** | **Get Fee for New Signal** | **Send Signal List** |
|------------|----------------------------------|----------------------------|---------------------|
| **Purpose** | Calculate fees for multiple signals | Calculate fee for single signal | Send multiple signals |
| **Input** | Array of signals | Single signal | Array of signals |
| **Output** | Fee breakdown for each signal | Single fee calculation | Send results for each signal |
| **Use Case** | Batch fee calculation | Single signal planning | Batch signal sending |

## Notes

- This endpoint calculates fees for multiple signals without actually sending them
- Each signal is processed individually, allowing for partial success scenarios
- The total fee is the sum of all successful signal fees
- Failed signal validations are reported individually without affecting other signals
- The endpoint requires a mnemonic to be created for the user
- Fee calculations are performed using the Fennel subservice for accuracy
- The response includes current balance information for budget planning
- Consider using this endpoint before sending large batches of signals
- Individual signal failures don't prevent the overall operation from completing
- The endpoint provides detailed error information for troubleshooting failed signals
