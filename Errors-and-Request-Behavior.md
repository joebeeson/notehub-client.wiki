# Errors and request behavior

## Exceptions

| Situation | Exception |
| --- | --- |
| HTTP 401 | `NotehubAuthenticationError` |
| HTTP 403 | `NotehubPermissionError` |
| HTTP 429 | `NotehubRateLimitError` |
| Other non-success HTTP response | `NotehubAPIError` |
| HTTP transport failure | `NotehubTransportError` |
| Invalid JSON or malformed named response | `NotehubResponseError` |
| Missing optional dependency or OAuth failure | `NotehubDependencyError` or `NotehubOAuthError` |

The API exceptions expose `status_code` and `retry_after` where an HTTP response exists. Their messages do not include raw response bodies or transport details, helping avoid accidental disclosure of credentials or application data.

## Timeouts, redirects, and retries

The default timeout is 30 seconds. Requests do not follow redirects and are not retried automatically. Each fetched page is a separate API request. Implement retry and backoff in the application when appropriate, and honor `Retry-After` for rate limits. Also account for Notehub request limits shared across projects on a billing account.

## Logging

The client logs request method, path, status, duration, and selected failure metadata. It avoids logging credentials and response bodies. Applications can configure the standard Python logging system for the `notehub_client` logger hierarchy.

## API acceptance and device behavior

A successful Notes or environment-variable write confirms the API request result only. It does not confirm that the device is connected, has synchronized, or applied the value. Device behavior depends on Notehub and device connectivity and synchronization timing.
