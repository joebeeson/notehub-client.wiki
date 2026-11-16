# Installation and authentication

## Install from GitHub

The package is not published on PyPI yet. Install the repository's default branch with:

```console
pip install "notehub-client @ git+https://github.com/joebeeson/notehub-client.git"
```

Optional dependencies are installed with extras:

```console
pip install "notehub-client[oauth] @ git+https://github.com/joebeeson/notehub-client.git"
```

The `oauth` extra adds Authlib for OAuth client credentials. See [optional runtimes](https://github.com/joebeeson/notehub-client/wiki/Optional-Runtimes) for the `cli`, `tui`, and `api` extras.

## Personal Access Token

Create a Personal Access Token in Notehub's API Access settings and grant only the project roles and permissions the application needs. Store it outside source control, such as in an environment variable or secret manager.

```python
import asyncio
import os

from notehub_client import NotehubClient


async def main() -> None:
    async with NotehubClient(os.environ["NOTEHUB_TOKEN"]) as client:
        project = await client.projects.get("app:your-project-uid")
        print(project.get("uid"))


asyncio.run(main())
```

The token is sent as a Bearer token. The generic request method does not allow callers to replace the authentication header.

## OAuth client credentials

Install the `oauth` extra, then pass a `NotehubOAuthTokenProvider` to the client:

```python
import asyncio

from notehub_client import NotehubClient
from notehub_client.oauth import NotehubOAuthTokenProvider


async def main() -> None:
    provider = NotehubOAuthTokenProvider(
        client_id="your-client-id",
        client_secret="your-client-secret",
    )
    try:
        async with NotehubClient(token_provider=provider) as client:
            project = await client.projects.get("app:your-project-uid")
            print(project.get("uid"))
    finally:
        await provider.aclose()


asyncio.run(main())
```

The provider performs Notehub's client-credentials exchange, renews before the reported expiry, and serializes concurrent renewal so callers share one exchange. Keep an externally supplied provider open for as long as the client uses it.

The lock matters when two requests arrive together and the access token is missing or near expiry:

```mermaid
sequenceDiagram
    participant App
    participant Client as NotehubClient
    participant Provider as Token provider
    participant Notehub
    App->>Client: Start request A
    App->>Client: Start request B
    Client->>Provider: Request token A
    activate Provider
    Provider->>Notehub: Exchange credentials if token needs renewal
    Client->>Provider: Request token B
    Note over Provider: B waits for the renewal lock
    Notehub-->>Provider: Access token and expiry
    Provider-->>Client: Return valid token A
    deactivate Provider
    activate Provider
    Note over Provider: Token is now cached and valid
    Provider-->>Client: Return the same token to B
    deactivate Provider
    Client->>Notehub: Send authenticated API requests
```

## Your own async token provider

`token_provider=` accepts an async callable that returns a nonempty Bearer token. The caller owns that provider's lifetime. Pass exactly one of `token` or `token_provider`.

## HTTP client lifetime

`NotehubClient` is an async context manager. It closes the `httpx.AsyncClient` it creates. If you pass `http_client=`, the client leaves it open because your application owns it. You can also close an owned client explicitly with `await client.aclose()`.
