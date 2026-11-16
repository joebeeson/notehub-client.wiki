# Optional runtimes

The package has optional command-line, terminal UI, and local HTTP API entry points. They load their dependencies only when started, so the base client does not import these runtime packages.

## Click CLI scaffold

Install the `cli` extra, then run `notehub` or `notehub-client cli`. The Click group currently has version and help output but no application commands.

## Textual TUI scaffold

Install the `tui` extra, then run `notehub-client tui` or `notehub-client-tui`. The Textual runtime is scaffolded and exits with a message that it has no interface yet.

## FastAPI health API

Install the `api` extra, then start the local server with `notehub-client api` or `notehub-client-api`. It binds to `127.0.0.1:8000` by default; `--host` and `--port` change the bind address and port.

The runtime currently exposes only two health routes:

| Route | Meaning |
| --- | --- |
| `GET /health/live` | The server process is responding. |
| `GET /health/ready` | A `NOTEHUB_TOKEN` is present and accepted by local client validation. |

Readiness does not make a Notehub request or prove that credentials are valid with Notehub. The app creates a `NotehubClient` for the server lifespan when the token passes local validation, then closes it when the server stops. This is a local health API scaffold; it does not yet expose Notehub project or device operations over HTTP.

These runtimes have different levels of completion: the async Python client is the usable interface; the CLI has no application commands, the TUI has no interface, and the HTTP API currently has health routes only. See [installation](https://github.com/joebeeson/notehub-client/wiki/Installation-and-Authentication) for extras.
