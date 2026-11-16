# Code map

The package lives under `src/notehub_client/` and uses small domain modules around a shared async client.

| Path | Responsibility |
| --- | --- |
| `client.py` | `NotehubClient`, HTTP transport ownership, authentication, request execution, and shared facades |
| `resources/` | Named operations grouped by Notehub domain |
| `filters/` | Immutable filter models, query composition, and pagination values |
| `typing/` | JSON, query, wire-value, and response type contracts |
| `constants.py` | API origin, timeout/page defaults, and wire enums |
| `helpers/` | Public reusable authentication, path, and response helpers |
| `errors.py` | Public exception types |
| `oauth.py` | Optional OAuth client-credentials token provider |
| `runtimes/` | Lazily loaded CLI, TUI, and FastAPI health entry points |

Tests live under `tests/unit/`, arranged by domain. The package source also contains a small doctest on query composition. See [testing and checks](https://github.com/joebeeson/notehub-client/wiki/Testing-and-Checks) and [adding an operation](https://github.com/joebeeson/notehub-client/wiki/Adding-an-Operation).
