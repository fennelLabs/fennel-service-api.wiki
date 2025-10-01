# Get Signals in Range

```HTTP
GET /v1/fennel/get_signals_in_range/<int:start_index>/<int:end_index>/
```

Retrieves signals within a specific range of IDs. This endpoint allows users to fetch signals between a start and end index, providing efficient pagination and range-based signal retrieval.

## Authentication

This endpoint requires authentication.

**Authentication Type**: Token Authentication  
**Required**: Valid user token  
**User Requirements**: User must be authenticated and have a valid account

## URL Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `start_index` | integer | Yes | The starting signal ID (inclusive) |
| `end_index` | integer | Yes | The ending signal ID (inclusive) |

### Parameter Details

- **start_index**: The lowest signal ID to include in the range (inclusive)
- **end_index**: The highest signal ID to include in the range (inclusive)
- **Range**: The range includes both start_index and end_index

## Query Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `include-inactive` | boolean | No | Whether to include inactive signals (default: false) |

### Parameter Details

- **include-inactive**: When set to `true`, includes signals that have been discontinued or marked as inactive.

## Response

### Success Response (200 OK)

```json
[
  {
    "id": 100,
    "signal_text": "WF1A00E183D4F2B8C7E9A1B2C3D4E5F6G7H8I9J0K1L2M3N4O5P6Q7R8S9T0U1V2W3X4Y5Z6",
    "sender": "username",
    "timestamp": "2024-01-15T10:30:00Z",
    "synced": true,
    "active": true,
    "tx_hash": "0x1234567890abcdef...",
    "mempool_timestamp": "2024-01-15T10:30:05Z",
    "viewers": ["group1", "group2"]
  },
  {
    "id": 101,
    "signal_text": "WF1A00E183D4F2B8C7E9A1B2C3D4E5F6G7H8I9J0K1L2M3N4O5P6Q7R8S9T0U1V2W3X4Y5Z6",
    "sender": "alice",
    "timestamp": "2024-01-15T11:15:00Z",
    "synced": true,
    "active": true,
    "tx_hash": "0xabcdef1234567890...",
    "mempool_timestamp": "2024-01-15T11:15:05Z",
    "viewers": []
  }
]
```

**Response Fields:**
- `id` (integer): Unique signal identifier
- `signal_text` (string): The WhiteFlag-encoded signal content
- `sender` (string): Username of the signal sender
- `timestamp` (string): When the signal was created (ISO 8601 format)
- `synced` (boolean): Whether the signal has been synced to the blockchain
- `active` (boolean): Whether the signal is currently active
- `tx_hash` (string): Blockchain transaction hash (if synced)
- `mempool_timestamp` (string): When the signal was added to mempool
- `viewers` (array): List of API groups that can view this signal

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

## Example Usage

### Get Signals in Range

```bash
curl -X GET "https://fennel.network/api/v1/fennel/get_signals_in_range/100/110/" \
  -H "Authorization: Token your_auth_token_here" \
  -H "Content-Type: application/json"
```

### Get Signals in Range Including Inactive

```bash
curl -X GET "https://fennel.network/api/v1/fennel/get_signals_in_range/100/110/?include-inactive=true" \
  -H "Authorization: Token your_auth_token_here" \
  -H "Content-Type: application/json"
```

### Success Response Example

```json
[
  {
    "id": 100,
    "signal_text": "WF1A00E183D4F2B8C7E9A1B2C3D4E5F6G7H8I9J0K1L2M3N4O5P6Q7R8S9T0U1V2W3X4Y5Z6",
    "sender": "alice",
    "timestamp": "2024-01-15T14:22:33Z",
    "synced": true,
    "active": true,
    "tx_hash": "0xabcdef1234567890...",
    "mempool_timestamp": "2024-01-15T14:22:38Z",
    "viewers": []
  },
  {
    "id": 101,
    "signal_text": "WF1A00E183D4F2B8C7E9A1B2C3D4E5F6G7H8I9J0K1L2M3N4O5P6Q7R8S9T0U1V2W3X4Y5Z6",
    "sender": "bob",
    "timestamp": "2024-01-15T15:30:45Z",
    "synced": true,
    "active": false,
    "tx_hash": "0x1234567890abcdef...",
    "mempool_timestamp": "2024-01-15T15:30:50Z",
    "viewers": ["group1"]
  }
]
```

## Processing Flow

1. **Authentication Validation**: Verifies the provided authentication token
2. **User Identification**: Identifies the authenticated user
3. **Range Parameter Validation**: Validates start_index and end_index parameters
4. **Permission Filtering**: Filters signals based on user's API group permissions
5. **Range Filtering**: Filters signals within the specified ID range
6. **Active Filtering**: Optionally filters out inactive signals
7. **Response**: Returns matching signals ordered by timestamp (newest first)

## Range Functionality

### ID Range Filtering
- **Inclusive Range**: Both start_index and end_index are included in the results
- **Primary Key Range**: Uses Django's `pk__range` filter for efficient database queries
- **Sequential IDs**: Assumes signal IDs are sequential integers

### Permission System
The endpoint respects the API group permission system:
- **Public Signals**: Signals with no viewers (accessible to all authenticated users)
- **Group Signals**: Signals with specific viewers (only accessible to users in those groups)
- **User Groups**: Automatically filters based on user's API group memberships

### Signal Status
- **Active Signals**: By default, only active signals are returned
- **Inactive Signals**: Can be included by setting `include-inactive=true`
- **Inactive signals** are those that have been discontinued or marked as inactive

## Use Cases

### Pagination
- **Efficient Pagination**: Retrieve signals in chunks for pagination
- **Range-based Navigation**: Navigate through signals using ID ranges
- **Batch Processing**: Process signals in batches for efficiency

### Data Synchronization
- **Incremental Sync**: Sync new signals since last update
- **Range-based Updates**: Update specific ranges of signals
- **Data Migration**: Migrate signals in manageable chunks

### Signal Management
- **Bulk Operations**: Perform operations on ranges of signals
- **Data Analysis**: Analyze signals within specific ID ranges
- **Archive Management**: Manage archived signals in ranges

## Error Handling

### Common Error Scenarios

#### Invalid Range Parameters
```json
{
  "detail": "Authentication credentials were not provided."
}
```
**Resolution**: Provide valid authentication token and ensure range parameters are valid integers

#### Invalid Authentication Token
```json
{
  "detail": "Authentication credentials were not provided."
}
```
**Resolution**: Provide a valid authentication token

#### No Results Found
```json
[]
```
**Resolution**: This is normal behavior when no signals exist in the specified range

## Integration Notes

### API Group Permissions
The endpoint automatically filters results based on the user's API group memberships:
- Users can only see signals they have permission to view
- Public signals (no viewers) are visible to all authenticated users
- Group-specific signals are only visible to group members

### Performance Considerations
- **Range Queries**: Uses efficient primary key range queries
- **Database Indexing**: Ensure proper indexing on signal ID for fast range queries
- **Result Limiting**: Consider the size of the range to avoid large result sets

### Response Format
- **Array Response**: Always returns an array, even for single results
- **Ordered Results**: Results are ordered by timestamp (newest first)
- **Complete Data**: Returns full signal objects with all metadata

## Security Considerations

### Access Control
- **Authentication Required**: All requests must include valid authentication
- **Group Permissions**: Respects API group permission system
- **User Isolation**: Users can only access signals they have permission to view

### Data Privacy
- **Content Filtering**: Only returns signals the user has permission to see
- **Group Restrictions**: Enforces group-based access control
- **Secure Transmission**: All communication over HTTPS

## Best Practices

### Range Selection
- **Reasonable Ranges**: Use reasonable range sizes to avoid large result sets
- **Sequential IDs**: Ensure signal IDs are sequential for predictable ranges
- **Range Validation**: Validate range parameters before making requests

### Performance
- **Range Size**: Keep ranges reasonably sized for optimal performance
- **Caching**: Cache frequently accessed ranges
- **Indexing**: Ensure proper database indexing for range queries

### Error Handling
- **Empty Results**: Handle empty result arrays gracefully
- **Authentication**: Implement proper authentication error handling
- **Range Validation**: Validate range parameters before making requests

## Comparison with Other Endpoints

| **Aspect** | **Get Signals in Range** | **Get Signals** | **Search Signals** |
|------------|-------------------------|-----------------|-------------------|
| **Purpose** | Get signals by ID range | Get recent signals | Search by content |
| **Input** | Start/end index | Optional filters | Query string |
| **Output** | Array of signals | Array of signals | Array of signals |
| **Use Case** | Pagination/ranges | General browsing | Content discovery |

## Notes

- This endpoint retrieves signals within a specific ID range for efficient pagination
- Results are automatically filtered based on the user's API group permissions
- The range is inclusive of both start_index and end_index
- By default, only active signals are returned unless `include-inactive=true` is specified
- Results are ordered by timestamp with the newest signals first
- The endpoint uses efficient primary key range queries for optimal performance
- Consider using reasonable range sizes to avoid large result sets
- The endpoint respects the API group permission system for secure access control
- Range-based queries are ideal for pagination and batch processing scenarios
- Signal IDs should be sequential integers for predictable range behavior
