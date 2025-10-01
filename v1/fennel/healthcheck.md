# Fennel Healthcheck

```HTTP
GET /v1/fennel/healthcheck/
```

Checks the health status of the Fennel subservice connection. This endpoint verifies that the API can communicate with the blockchain backend services.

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

Returns a 404 error if the subservice is not accessible.

## Example Usage

```bash
curl -X GET https://fennel.network/api/v1/fennel/healthcheck/
```

## Notes

- This endpoint tests connectivity to the Fennel subservice
- Used for monitoring and health checks of the blockchain infrastructure
- Returns a simple "Ok" string when the subservice is reachable
- Does not require authentication, making it suitable for external monitoring
- Timeout is set to [TIMEOUT_DURATION] for the subservice connection
- If the subservice is down, this endpoint will return a 404 error
