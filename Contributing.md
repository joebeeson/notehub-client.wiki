# Contributing

Contributions should keep the public API, implementation, examples, and documentation aligned. Start by reviewing the repository code and current CI workflow, then open a pull request with a focused change and a clear description of its behavior.

## Local setup

Install the project and all dependency groups and extras with:

```console
just sync
```

The project uses Python 3.11 or newer, `uv` for dependency management, and `just` for common recipes. See [testing and checks](https://github.com/joebeeson/notehub-client/wiki/Testing-and-Checks).

## Before opening a pull request

- Add or update focused tests for behavior changes.
- Update public docstrings and the affected wiki guide when a public method or contract changes.
- Run the relevant checks and describe the outcome in the pull request.
- Keep named methods aligned with Notehub's documented endpoint and response behavior.
- Do not include real tokens, secrets, device identifiers, or account data in examples or logs.

## Design boundaries

The client is async and HTTPX based. `NotehubClient` owns the transport it creates and leaves an injected HTTP client open. Domain facades contain named operations; filters and pagination values are reusable immutable inputs; response `TypedDict`s describe named read data. The generic `request()` method remains available for other documented `/v1/` endpoints.

Please keep optional runtimes isolated from the base client imports. The CLI and TUI are scaffolds, so proposed runtime behavior should be documented as current only after it is implemented.
