# Live Check

```HTTP
GET /v1/livecheck/
```

Performs a comprehensive health check of the Fennel API system by verifying connectivity to all critical dependencies. This endpoint checks the availability of both the Fennel CLI service and the Subservice to ensure the entire system is operational.

## Authentication

This endpoint does not require authentication.

## Request Body

This endpoint does not require a request body.

## Response

### Success Response (200 OK)

**Empty Response**: When all dependencies are healthy, the endpoint returns an empty response with HTTP 200 status and 0 content length.

**Response Headers:**
```
HTTP/2 200 
content-length: 0
vary: Accept, Cookie, Origin
allow: GET, OPTIONS
x-frame-options: DENY
x-content-type-options: nosniff
referrer-policy: same-origin
cross-origin-opener-policy: same-origin
strict-transport-security: max-age=31536000; includeSubDomains
```

### Error Response (404 Not Found)

```html
<!doctype html>
<html lang="en">
<head>
  <title>Not Found (404)</title>
</head>
<body>
  <h1>Not Found (404)</h1><p></p>
</body>
</html>
```

**404 Error**: When any dependency is unreachable, the endpoint returns a 404 Not Found error.

## Example Usage

```bash
curl -X GET https://fennel.network/api/v1/livecheck/
```

## Processing Flow

1. **Fennel CLI Check**: Makes a GET request to `{CLI_SERVICE_URL}/v1/hello_there/` with 5-second timeout
2. **Subservice Check**: Makes a GET request to `{SUBSERVICE_URL}/healthcheck` with 5-second timeout
3. **Response**: Returns empty JSON on success, 404 error on any failure

## Dependencies Checked

### Fennel CLI Service
- **Endpoint**: `{CLI_SERVICE_URL}/v1/hello_there/`
- **Timeout**: [TIMEOUT_DURATION]
- **Expected Response**: HTTP 200
- **Purpose**: Verifies the Fennel CLI service is operational

### Subservice
- **Endpoint**: `{SUBSERVICE_URL}/healthcheck`
- **Timeout**: [TIMEOUT_DURATION]
- **Expected Response**: HTTP 200
- **Purpose**: Verifies the Node.js subservice is operational

## Error Conditions

### Fennel CLI Unreachable
- **Error**: `bitwise is unreachable`
- **Response**: 404 Not Found
- **Cause**: Fennel CLI service is down or unreachable

### Subservice Unreachable
- **Error**: `subservice is unreachable`
- **Response**: 404 Not Found
- **Cause**: Subservice is down or unreachable

### Timeout
- **Response**: 404 Not Found
- **Cause**: Either service takes longer than [TIMEOUT_DURATION] to respond

## Use Cases

### System Monitoring
- Monitor overall system health
- Verify all critical services are operational
- Check system availability before operations

### Load Balancer Health Checks
- Use as health check endpoint for load balancers
- Ensure traffic is only routed to healthy instances
- Automatic failover when services are down

### DevOps Monitoring
- Integrate with monitoring systems
- Set up alerts for service failures
- Track system uptime and availability

### API Gateway Health Checks
- Verify API gateway can reach all dependencies
- Ensure end-to-end connectivity
- Validate service mesh health

## Integration Notes

### Environment Variables
The endpoint uses the following environment variables:
- `CLI_SERVICE_URL`: URL of the Fennel CLI service
- `SUBSERVICE_URL`: URL of the Subservice

### Timeout Configuration
- **Request Timeout**: [TIMEOUT_DURATION] per service check
- **Total Timeout**: Maximum 10 seconds (5s + 5s)
- **Fail Fast**: Returns 404 immediately if any service fails

### Response Format
- **Success**: Empty response (0 content length)
- **Failure**: HTML 404 error page
- **No Authentication**: Public endpoint, no token required
- **Response Time**: Typically < 0.1 seconds when healthy

## Comparison with Other Health Endpoints

### `/v1/healthcheck/`
- **Purpose**: Basic API service health
- **Dependencies**: None
- **Response**: Empty response (0 bytes)
- **Use Case**: Simple service availability

### `/v1/livecheck/`
- **Purpose**: Comprehensive system health
- **Dependencies**: Fennel CLI + Subservice
- **Response**: Empty response (0 bytes) or 404
- **Use Case**: Full system validation

### `/v1/fennel/healthcheck/`
- **Purpose**: Subservice health only
- **Dependencies**: Subservice
- **Response**: `"Ok"` (4 bytes)
- **Use Case**: Subservice monitoring

### `/v1/whiteflag/healthcheck/`
- **Purpose**: Fennel CLI health only
- **Dependencies**: Fennel CLI
- **Response**: `"Ok"` (4 bytes)
- **Use Case**: Fennel CLI monitoring

## Security Considerations

### Public Access
- No authentication required
- Safe to expose to monitoring systems
- No sensitive information returned

### Information Disclosure
- Does not expose internal service details
- Only indicates overall system health
- No error details in response

## Best Practices

### Monitoring Integration
- Use for automated health checks
- Set up alerts for 404 responses
- Monitor response times

### Load Balancer Configuration
- Configure as health check endpoint
- Set appropriate timeout values
- Use for automatic failover

### Error Handling
- Treat 404 as system failure
- Implement retry logic for transient failures
- Log health check failures for debugging

## Notes

- This endpoint is critical for system monitoring
- Returns 200 only when ALL dependencies are healthy
- Use for comprehensive system health validation
- Essential for production monitoring and alerting
- No authentication required for monitoring systems
- Timeout is set to [TIMEOUT_DURATION] per service check
- Fails fast - returns 404 immediately on any service failure
