# Get Signal by ID

```HTTP
GET /v1/fennel/get_signal_by_id/<int:signal_id>/
```

Retrieves a specific signal by its unique identifier. This endpoint allows users to fetch detailed information about a particular signal, including its content, metadata, and status.

## Authentication

This endpoint requires authentication.

**Authentication Type**: Token Authentication  
**Required**: Valid user token  
**User Requirements**: User must be authenticated and have a valid account

## URL Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `signal_id` | integer | Yes | The unique identifier of the signal to retrieve |

### Parameter Details

- **signal_id**: The unique integer identifier of the signal. This is the primary key of the signal in the database.

## Response

### Success Response (200 OK)

```json
{
  "id": 123,
  "signal_text": "WF1A00E183D4F2B8C7E9A1B2C3D4E5F6G7H8I9J0K1L2M3N4O5P6Q7R8S9T0U1V2W3X4Y5Z6",
  "sender": "username",
  "timestamp": "2024-01-15T10:30:00Z",
  "synced": true,
  "active": true,
  "tx_hash": "0x1234567890abcdef...",
  "mempool_timestamp": "2024-01-15T10:30:05Z",
  "viewers": ["group1", "group2"],
  "block_number": 258844,
  "block_hash": "0xabcdef1234567890...",
  "extrinsic_index": 1,
  "execution_success": true,
  "finalized": true
}
```

**Response Fields:**
- `id` (integer): Unique signal identifier
- `signal_text` (string): The WhiteFlag-encoded signal content (binary hex format since Oct 12, 2025)
- `sender` (string): Username of the signal sender
- `timestamp` (string): When the signal was created (ISO 8601 format)
- `synced` (boolean): Whether the signal has been synced to the blockchain
- `active` (boolean): Whether the signal is currently active
- `tx_hash` (string): Blockchain transaction hash (if synced)
- `mempool_timestamp` (string): When the signal was added to mempool
- `viewers` (array): List of API groups that can view this signal
- `block_number` (integer): Block number containing the transaction *(Available for signals after Oct 10, 2025)*
- `block_hash` (string): Hash of the block containing the transaction *(Available for signals after Oct 10, 2025)*
- `extrinsic_index` (integer): Position within the block *(Available for signals after Oct 10, 2025)*
- `execution_success` (boolean): Whether the transaction executed successfully *(Available for signals after Oct 10, 2025)*
- `finalized` (boolean): Whether the block has been finalized (irreversible) *(Available for signals after Oct 10, 2025)*

> **Important**: As of October 12, 2025, WhiteFlag signals are stored in **binary hex format** (not ASCII). This ensures:
> - **50% storage reduction** (each byte requires 1 byte instead of 2)
> - **Full interoperability** with other WhiteFlag protocol implementations
> - **Correct decoding** of the "WF" prefix (bytes 0x57 0x46)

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

### Error Response (404 Not Found)

```json
{
  "detail": "Not found."
}
```

**Error Conditions:**
- Signal with the specified ID does not exist
- Signal ID is invalid or malformed

## Example Usage

### Get Signal by ID

```bash
curl -X GET "https://fennel.network/api/v1/fennel/get_signal_by_id/123/" \
  -H "Authorization: Token your_auth_token_here" \
  -H "Content-Type: application/json"
```

### Success Response Example

```json
{
  "id": 123,
  "signal_text": "WF1A00E183D4F2B8C7E9A1B2C3D4E5F6G7H8I9J0K1L2M3N4O5P6Q7R8S9T0U1V2W3X4Y5Z6",
  "sender": "alice",
  "timestamp": "2024-01-15T14:22:33Z",
  "synced": true,
  "active": true,
  "tx_hash": "0xabcdef1234567890...",
  "mempool_timestamp": "2024-01-15T14:22:38Z",
  "viewers": []
}
```

### Error Response Example

```json
{
  "detail": "Not found."
}
```

## Processing Flow

1. **Authentication Validation**: Verifies the provided authentication token
2. **User Identification**: Identifies the authenticated user
3. **Signal ID Validation**: Validates the signal_id parameter
4. **Database Lookup**: Queries the database for the signal with the specified ID
5. **Signal Serialization**: Serializes the signal data using the signal serializer
6. **Response**: Returns the signal data or appropriate error

## Signal Data Structure

### Core Fields
- **ID**: Unique identifier for the signal
- **Signal Text**: WhiteFlag-encoded content of the signal
- **Sender**: Username of the user who created the signal
- **Timestamp**: Creation timestamp in ISO 8601 format

### Status Fields
- **Synced**: Boolean indicating if the signal has been successfully sent to the blockchain
- **Active**: Boolean indicating if the signal is currently active (not discontinued)
- **TX Hash**: Blockchain transaction hash (only present if synced)
- **Mempool Timestamp**: When the signal was added to the blockchain mempool

### Permission Fields
- **Viewers**: Array of API group names that have permission to view this signal

## Use Cases

### Signal Verification
- **Content Verification**: Verify the exact content of a specific signal
- **Status Checking**: Check if a signal has been synced to the blockchain
- **Metadata Retrieval**: Get detailed metadata about a signal

### Signal Management
- **Signal Reference**: Reference a specific signal in other operations
- **Signal Analysis**: Analyze individual signals for debugging or analysis
- **Signal Tracking**: Track the status and progress of specific signals

### Integration Scenarios
- **API Integration**: Retrieve specific signals for external system integration
- **Data Synchronization**: Sync signal data with external systems
- **Audit Trails**: Create audit trails by referencing specific signals

## Error Handling

### Common Error Scenarios

#### Signal Not Found
```json
{
  "detail": "Not found."
}
```
**Resolution**: Verify the signal ID exists and is correct

#### Invalid Authentication Token
```json
{
  "detail": "Authentication credentials were not provided."
}
```
**Resolution**: Provide a valid authentication token

#### Invalid Signal ID Format
```json
{
  "detail": "Not found."
}
```
**Resolution**: Ensure the signal ID is a valid integer

## Integration Notes

### Signal Serialization
The endpoint uses the signal serializer to format the response:
- **Consistent Format**: Ensures consistent data structure across all signal endpoints
- **Complete Data**: Returns all available signal metadata
- **Type Safety**: Properly typed fields for reliable integration

### Database Operations
- **Primary Key Lookup**: Uses the signal ID for efficient database queries
- **404 Handling**: Returns 404 for non-existent signals
- **Error Handling**: Graceful handling of database errors

### Response Format
- **Single Object**: Returns a single signal object (not an array)
- **Complete Metadata**: Includes all available signal information
- **Consistent Structure**: Follows the same structure as other signal endpoints

## Security Considerations

### Access Control
- **Authentication Required**: All requests must include valid authentication
- **No Permission Filtering**: This endpoint does not filter by API group permissions
- **Direct Access**: Provides direct access to any signal by ID

### Data Privacy
- **Signal Content**: Returns the full signal content including WhiteFlag-encoded text
- **Metadata Exposure**: Exposes all signal metadata including sender and timestamps
- **No Content Filtering**: Does not filter content based on user permissions

## Best Practices

### Signal ID Management
- **Valid IDs**: Always use valid, existing signal IDs
- **ID Validation**: Validate signal IDs before making requests
- **Error Handling**: Handle 404 responses gracefully

### Performance
- **Efficient Lookup**: Primary key lookups are very efficient
- **Caching**: Consider caching frequently accessed signals
- **Rate Limiting**: Implement rate limiting for high-volume usage

### Error Handling
- **404 Handling**: Always handle the case where a signal doesn't exist
- **Authentication**: Implement proper authentication error handling
- **Validation**: Validate signal IDs before making requests

## Comparison with Other Endpoints

| **Aspect** | **Get Signal by ID** | **Search Signals** | **Get Signals** |
|------------|---------------------|-------------------|-----------------|
| **Purpose** | Get specific signal | Search by content | Get recent signals |
| **Input** | Signal ID | Query string | Optional filters |
| **Output** | Single signal | Array of signals | Array of signals |
| **Use Case** | Direct retrieval | Content discovery | General browsing |

## Notes

- This endpoint provides direct access to any signal by its unique ID
- The endpoint does not filter results based on API group permissions
- Returns complete signal metadata including blockchain transaction information
- Uses database query methods for efficient error handling
- The response format is consistent with other signal endpoints
- Signal IDs are unique integers that serve as primary keys
- The endpoint is optimized for single signal retrieval operations
- Consider implementing permission checks if signal access control is required
- The signal_text field contains WhiteFlag-encoded content that may need decoding
- All timestamps are in ISO 8601 format for consistent parsing
