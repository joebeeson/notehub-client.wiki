# Operations reference

Named operations are grouped by domain facade on `NotehubClient`. Read methods return the documented `TypedDict` response contracts from `notehub_client.typing`; write operations and generic requests return recursive `JSONValue`s unless noted otherwise.

| Facade | Operations |
| --- | --- |
| `projects` | `get()`, `list()` |
| `devices` | `list()`, `iter()`, `collect()`, `get()`, `list_sessions()`, `latest()`, `get_environment()`, `set_environment()`, `delete_environment_variable()`, `list_for_fleet()` |
| `events` | `list()`, `iter()`, `collect()`, `list_for_fleet()` |
| `fleets` | `list()` |
| `organizations` | `get()`, `balance_history()`, `list()` |
| `billing_accounts` | `list()`, `get()`, `balance_history()` |
| `notes` | `add_qi()`, `add_db()`, `update_db()`, `delete()` |
| `routes` | `list()` |
| `jobs` | `list()` |
| `monitors` | `list()` |
| `usage` | `get()` |

Method parameters and return contracts are defined by the Python signatures and the public types in `notehub_client.typing`. For current endpoint details, see the [Notehub API reference](https://dev.blues.io/api-reference/notehub-api/).

## Pagination methods

- Device and event `list()` methods return one page.
- Device and event `iter()` methods yield items as pages are fetched.
- Device and event `collect()` methods return all matching items as a list.
- `devices.list_for_fleet()` and `events.list_for_fleet()` each return one fleet-scoped page.

See [devices and fleets](https://github.com/joebeeson/notehub-client/wiki/Devices-and-Fleets) and [events and cursors](https://github.com/joebeeson/notehub-client/wiki/Events-and-Cursors) for usage and pagination behavior.
