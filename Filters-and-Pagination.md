# Filters and pagination

Named operations accept immutable filter objects or any object that implements the `QueryFilter` protocol. You can also use `filters.Query` and its fluent methods to compose a query.

The examples below are snippets for an async function with an open `NotehubClient` named `client`.

## Filter model example

```python
from notehub_client import constants, filters

selection = filters.EventFilters(
    files=("sensors.qo",),
    device_uids=("dev:your-device-uid",),
    start_date=1_735_689_600,
    date_type=constants.EventDateTypeWire.CAPTURED,
)

page = await client.events.list(
    "app:your-project-uid",
    filters=selection,
    pagination=filters.cursor(),
)
```

Filter models are frozen dataclasses. Event date and sort values accept either strings or the corresponding `str, Enum` values from `notehub_client.constants`.

## Fluent query composition

```python
query = (
    filters.devices("dev:your-device-uid")
    .files("sensors.qo")
    .date_range(start=1_735_689_600)
    .date_type(constants.EventDateTypeWire.CAPTURED)
    .sort_order(constants.EventSortOrderWire.ASC)
)

page = await client.events.list("app:your-project-uid", filters=query)
```

Selectors such as device and fleet UIDs are sent as repeated query keys. Notehub's `files` filter is sent as a comma-separated value. Combining filters that specify the same wire key raises `ValueError`; values are not silently overwritten.

## Pagination choices

```python
filters.page(page_size=100, page_num=1)  # Device page-number pagination
filters.cursor("0", page_size=100)      # Event cursor pagination
```

Devices use page numbers. Events use cursors; event cursor requests cannot be combined with page numbers or sorting parameters. Use `list()` to inspect a single page, `iter()` to consume a collection lazily, and `collect()` to materialize it as a list.

## Custom filters

An application-specific filter can implement `to_query_params()` and return a mapping of query keys to supported `QueryValue`s. `filters.QueryFilter` is a runtime-checkable protocol, and `filters.QueryValue` is available from `notehub_client.typing.query`.
