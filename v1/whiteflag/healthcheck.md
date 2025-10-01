# WhiteFlag Healthcheck

```HTTP
GET /v1/whiteflag/healthcheck/
```

Checks the health status of the WhiteFlag CLI service connection. This endpoint verifies that the API can communicate with the WhiteFlag protocol encoding/decoding service.

## Authentication

This endpoint does not require authentication.

## Request Body

This endpoint does not require a request body.

## Response

### Success Response (200 OK)

```
"Ok"
```

### Error Response (404 Not Found)

Returns a 404 error if the WhiteFlag CLI service is not accessible.

## Example Usage

```bash
curl -X GET https://fennel.network/api/v1/whiteflag/healthcheck/
```

## Notes

- This endpoint tests connectivity to the WhiteFlag CLI service
- Used for monitoring and health checks of the WhiteFlag protocol infrastructure
- Returns a simple "Ok" string when the CLI service is reachable
- Does not require authentication, making it suitable for external monitoring
- Timeout is set to [TIMEOUT_DURATION] for the CLI service connection
- If the CLI service is down, this endpoint will return a 404 error
- The CLI service is essential for WhiteFlag message encoding and decoding operations
