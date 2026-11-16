# Notes and device environment

The `notes` facade adds, updates, and deletes notes. The `devices` facade reads and changes environment variables. These operations send API writes; a successful response does not show that a device has synchronized or applied the change.

The examples below assume an open `NotehubClient` named `client` inside an async function.

## Add a queue-in note

```python
result = await client.notes.add_qi(
    "app:your-project-uid",
    "dev:your-device-uid",
    "data.qi",
    {"command": "sample"},
)
```

`add_qi()` adds a note to a device's queue-in Notefile.

## Add, update, or delete a database note

```python
await client.notes.add_db(
    "app:your-project-uid", "dev:your-device-uid", "data.db", "sample-1", {"value": 12}
)
await client.notes.update_db(
    "app:your-project-uid", "dev:your-device-uid", "data.db", "sample-1", {"value": 13}
)
await client.notes.delete(
    "app:your-project-uid", "dev:your-device-uid", "data.db", "sample-1"
)
```

The methods return the API response as a recursive JSON value. Check the Notehub API reference for endpoint-specific semantics and permissions.

## Read or set environment variables

```python
current = await client.devices.get_environment(
    "app:your-project-uid", "dev:your-device-uid"
)

result = await client.devices.set_environment(
    "app:your-project-uid",
    "dev:your-device-uid",
    {"SAMPLE_INTERVAL": "60"},
)
```

`delete_environment_variable(project_uid, device_uid, key)` removes one override. The client reports the Notehub API response; device connectivity and synchronization timing determine when a device applies the change.
