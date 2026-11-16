# Devices and fleets

The `devices` and `fleets` facades provide named operations for project devices, fleet membership, sessions, latest events, and environment variables. See [operations](https://github.com/joebeeson/notehub-client/wiki/Operations-Reference) for the complete method list.

## List one page or iterate

Use `list()` when you need one page and its envelope. Use `iter()` to process devices page by page, or `collect()` when you explicitly want all matching devices in memory.

```python
import asyncio
import os

from notehub_client import NotehubClient, filters

async def main() -> None:
    async with NotehubClient(os.environ["NOTEHUB_TOKEN"]) as client:
        page = await client.devices.list(
            "app:your-project-uid",
            filters=filters.DeviceFilters(fleet_uids=("fleet:your-fleet-uid",)),
            pagination=filters.page(page_size=100, page_num=1),
        )
        print(page["has_more"])

        async for device in client.devices.iter("app:your-project-uid"):
            print(device["uid"], device.get("last_activity"))


asyncio.run(main())
```

Device iteration uses Notehub page-number pagination. It fetches the next page only when the current one says more results remain. A contradictory empty page raises `NotehubResponseError` instead of looping indefinitely.

## Look up a device

Inside an async function with an open client:

```python
device = await client.devices.get("app:your-project-uid", "dev:your-device-uid")
sessions = await client.devices.list_sessions(
    "app:your-project-uid", "dev:your-device-uid"
)
latest = await client.devices.latest("app:your-project-uid", "dev:your-device-uid")
```

`devices.get_environment()` reads configured and effective environment variables. To change them, see [notes and environment](https://github.com/joebeeson/notehub-client/wiki/Notes-and-Environment).

## Fleet operations

Use `fleets.list()` for project fleets, `devices.list_for_fleet()` for fleet membership, and `events.list_for_fleet()` for a page of fleet events. These are distinct operations under the `fleets`, `devices`, and `events` facades.

## Choose a memory strategy

- `list()` returns one typed response envelope and its pagination information.
- `iter()` yields items as pages arrive, so the application can process large collections without retaining every item.
- `collect()` returns a Python list and therefore keeps every result in memory.
