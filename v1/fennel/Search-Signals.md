# Search Signals

```HTTP
GET /v1/fennel/search_signals/
```

Searches for signals in the blockchain based on a query string. This endpoint allows users to find signals containing specific text content, with options to include inactive signals and filter by user's API group permissions.

## Authentication

This endpoint requires authentication.

**Authentication Type**: Token Authentication  
**Required**: Valid user token  
**User Requirements**: User must be authenticated and have a valid account

## Query Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `query` | string | Yes | The search term to look for in signal content |
| `include-inactive` | boolean | No | Whether to include inactive signals (default: false) |

### Parameter Details

- **query**: The text to search for within signal content. The search is case-insensitive and uses partial matching.
- **include-inactive**: When set to `true`, includes signals that have been discontinued or marked as inactive.

## Response

### Success Response (200 OK)

```json
[
  {
    "id": 123,
    "signal_text": "WF1A00E183D4F2B8C7E9A1B2C3D4E5F6G7H8I9J0K1L2M3N4O5P6Q7R8S9T0U1V2W3X4Y5Z6",
    "sender": "username",
    "timestamp": "2024-01-15T10:30:00Z",
    "synced": true,
    "active": true,
    "tx_hash": "0x1234567890abcdef...",
    "mempool_timestamp": "2024-01-15T10:30:05Z",
    "viewers": ["group1", "group2"]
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

### Search for Signals Containing "emergency"

```bash
curl -X GET "https://fennel.network/api/v1/fennel/search_signals/?query=emergency" \
  -H "Authorization: Token your_auth_token_here" \
  -H "Content-Type: application/json"
```

### Search Including Inactive Signals

```bash
curl -X GET "https://fennel.network/api/v1/fennel/search_signals/?query=test&include-inactive=true" \
  -H "Authorization: Token your_auth_token_here" \
  -H "Content-Type: application/json"
```

### Success Response Example

```json
[
  {
    "id": 456,
    "signal_text": "WF1A00E183D4F2B8C7E9A1B2C3D4E5F6G7H8I9J0K1L2M3N4O5P6Q7R8S9T0U1V2W3X4Y5Z6",
    "sender": "alice",
    "timestamp": "2024-01-15T14:22:33Z",
    "synced": true,
    "active": true,
    "tx_hash": "0xabcdef1234567890...",
    "mempool_timestamp": "2024-01-15T14:22:38Z",
    "viewers": []
  }
]
```

## Processing Flow

1. **Authentication Validation**: Verifies the provided authentication token
2. **User Identification**: Identifies the authenticated user
3. **Query Parameter Extraction**: Extracts search query and include-inactive flag
4. **Permission Filtering**: Filters signals based on user's API group permissions
5. **Content Search**: Searches for signals containing the query text (case-insensitive)
6. **Active Filtering**: Optionally filters out inactive signals
7. **Response**: Returns matching signals ordered by timestamp (newest first)

## Search Functionality

### Text Matching
- **Case Insensitive**: Search is not case-sensitive
- **Partial Matching**: Finds signals containing the search term anywhere in the content
- **Content Search**: Searches within the `signal_text` field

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

### Emergency Communications
- **Search for Alerts**: Find emergency signals and alerts
- **Crisis Management**: Locate crisis-related communications
- **Urgent Messages**: Search for urgent or time-sensitive signals

### Information Retrieval
- **Content Discovery**: Find signals containing specific topics or keywords
- **Historical Research**: Search through past signals for information
- **Data Analysis**: Analyze signal content for patterns or trends

### Signal Management
- **Content Verification**: Verify if specific content has been sent
- **Duplicate Detection**: Check for similar or duplicate signals
- **Archive Management**: Search through archived or inactive signals

## Error Handling

### Common Error Scenarios

#### Missing Query Parameter
```json
{
  "detail": "Authentication credentials were not provided."
}
```
**Resolution**: Provide a valid authentication token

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
**Resolution**: This is normal behavior when no signals match the search criteria

## Integration Notes

### API Group Permissions
The endpoint automatically filters results based on the user's API group memberships:
- Users can only see signals they have permission to view
- Public signals (no viewers) are visible to all authenticated users
- Group-specific signals are only visible to group members

### Performance Considerations
- **Database Indexing**: Ensure proper indexing on signal_text for fast searches
- **Result Limiting**: Consider implementing pagination for large result sets
- **Caching**: Consider caching frequently searched terms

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

### Search Optimization
- **Specific Queries**: Use specific search terms for better results
- **Query Length**: Avoid very short queries that might return too many results
- **Inactive Signals**: Only include inactive signals when necessary

### Performance
- **Pagination**: Consider implementing pagination for large result sets
- **Caching**: Cache frequently accessed search results
- **Indexing**: Ensure proper database indexing for search performance

### Error Handling
- **Empty Results**: Handle empty result arrays gracefully
- **Authentication**: Implement proper authentication error handling
- **Rate Limiting**: Consider implementing rate limiting for search requests

## Comparison with Other Endpoints

| **Aspect** | **Search Signals** | **Get Signals** | **Get Signal by ID** |
|------------|-------------------|-----------------|---------------------|
| **Purpose** | Search by content | Get recent signals | Get specific signal |
| **Input** | Query string | Optional filters | Signal ID |
| **Output** | Filtered results | Recent signals | Single signal |
| **Use Case** | Content discovery | General browsing | Specific retrieval |

## Notes

- This endpoint searches within the signal content using case-insensitive partial matching
- Results are automatically filtered based on the user's API group permissions
- The search is performed on the `signal_text` field which contains WhiteFlag-encoded content
- By default, only active signals are returned unless `include-inactive=true` is specified
- Results are ordered by timestamp with the newest signals first
- The endpoint respects the API group permission system for secure access control
- Consider implementing pagination for large result sets in production environments
- Search performance can be optimized with proper database indexing on the signal_text field
