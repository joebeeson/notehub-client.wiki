# Custom API requests

Named operations cover common Notehub calls. For another documented endpoint beneath `/v1/`, use `NotehubClient.request()` with a relative path.

```python
import asyncio
import os

from notehub_client import NotehubClient, helpers


async def main() -> None:
    project_uid = "app:your-project-uid"
    path = helpers.encode_path_segments("projects", project_uid, "fleets")
    async with NotehubClient(os.environ["NOTEHUB_TOKEN"]) as client:
        payload = await client.request("GET", path)
        print(payload)


asyncio.run(main())
```

Pass path components separately to `encode_path_segments()` when identifiers may contain reserved characters. The request path itself must not start with `/` or include a query string, fragment, or absolute URL.

## Query values and bodies

Inside the same async function and active client context, pass query values or a request body:

```python
payload = await client.request(
    "GET",
    path,
    params={"pageSize": 100, "fleetUID": ("fleet:one", "fleet:two")},
)

result = await client.request(
    "POST",
    "projects/app:your-project-uid/notes",
    json={"body": {"value": 12}},
)
```

Use `params=` for query parameters, `json=` for a JSON body, or `data=` for raw text or bytes. `json` and `data` cannot be used together. Query values support strings, numbers, booleans, or sequences of strings.

## Response and authentication behavior

The method returns `JSONValue`, a recursive JSON type, or `None` for an empty response. It validates JSON values but does not infer a typed endpoint contract. Authentication is controlled by the client's token or token provider; passing an `Authorization` header raises `ValueError`. See [errors and request behavior](https://github.com/joebeeson/notehub-client/wiki/Errors-and-Request-Behavior).
