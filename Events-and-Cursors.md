# Events and cursors

The `events` facade supports one-page reads, lazy cursor iteration, full collection, and a fleet event page.

## Stream matching events

```python
import asyncio
import os

from notehub_client import NotehubClient


async def main() -> None:
    async with NotehubClient(os.environ["NOTEHUB_TOKEN"]) as client:
        async for event in client.events.iter("app:your-project-uid"):
            print(event.get("device"), event.get("file"), event.get("body"))


asyncio.run(main())
```

`iter()` begins at cursor `"0"` by default and requests another page only when Notehub says more events remain. It raises `NotehubResponseError` if a required next cursor is missing or repeats, preventing a nonadvancing loop.

## Save a cursor and resume

Use `list()` when the application needs to persist the page envelope's `next_cursor`:

```python
async def fetch_page_and_cursor(client):
    page = await client.events.list("app:your-project-uid")
    return page["events"], page.get("next_cursor")
```

After processing the page's events, persist the returned cursor with the application's own storage. Pass that saved string to `filters.cursor()` when resuming:

```python
import asyncio
import os

from notehub_client import NotehubClient, filters


async def resume(saved_cursor: str) -> None:
    async with NotehubClient(os.environ["NOTEHUB_TOKEN"]) as client:
        async for event in client.events.iter(
            "app:your-project-uid",
            pagination=filters.cursor(saved_cursor),
        ):
            print(event)


asyncio.run(resume("your-saved-cursor"))
```

Persist the cursor only after the application has handled the corresponding events according to its own durability requirements. The client does not store checkpoints.

The iterator repeats this request-and-check cycle, yielding each page before deciding whether to stop, continue with a new cursor, or report a malformed response:

```mermaid
stateDiagram-v2
    [*] --> RequestPage
    RequestPage --> YieldEvents: page received
    YieldEvents --> Done: has_more is false
    YieldEvents --> CheckCursor: has_more is true
    CheckCursor --> RequestPage: next cursor is new
    CheckCursor --> ResponseError: cursor missing or repeated
    Done --> [*]
    ResponseError --> [*]
```

## Fetch a page or collect everything

```python
async def inspect_pages(client):
    page = await client.events.list("app:your-project-uid", pageSize=100)
    all_events = await client.events.collect("app:your-project-uid")
    return page, all_events
```

`list()` returns one typed page envelope, including `next_cursor` when supplied by Notehub. `collect()` drains the iterator into a list; use `iter()` for large event histories.

## Query and cursor constraints

Event filters support selectors, date bounds, date type, sorting, and selected fields. Cursor pagination cannot be combined with `pageNum`, `sortBy`, or `sortOrder`; Notehub requires those query modes to remain separate. See [filters and pagination](https://github.com/joebeeson/notehub-client/wiki/Filters-and-Pagination).
