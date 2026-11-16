# Adding an operation

Named operations are convenience methods around documented Notehub endpoints. Add them to the domain facade that owns the resource, keep request construction narrow, and validate response shapes where the client promises a typed read contract.

## Implementation path

1. Confirm the endpoint, permissions, request parameters, and response envelope in Blues' current Notehub API reference.
2. Add the method to the matching module in `src/notehub_client/resources/` and expose it through the facade already attached to `NotehubClient`.
3. Reuse shared helpers for path segments, query merging, and response validation. Keep user-controlled identifiers encoded as path segments.
4. Add or refine the relevant public response types in `src/notehub_client/typing/` when the method returns a named read shape.
5. Add focused unit tests for the request, parameters, response validation, and meaningful failure cases.
6. Update the operations reference and task guide. Keep examples executable and never include real credentials.

The generic `NotehubClient.request()` remains useful for endpoints that do not yet warrant a named operation. A named wrapper should make a recurring task easier and preserve a useful response contract.

## Keep writes explicit

Write methods should report the API response without claiming a device applied the change. Device synchronization is outside this client's HTTP request result. See [notes and environment](https://github.com/joebeeson/notehub-client/wiki/Notes-and-Environment).
