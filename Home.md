# notehub-client wiki

Welcome to the guides and reference for `notehub-client`, an unofficial async Python client for the Blues Notehub REST API.

Start with [installation and authentication](https://github.com/joebeeson/notehub-client/wiki/Installation-and-Authentication), then choose a task:

- [Read devices and fleets](https://github.com/joebeeson/notehub-client/wiki/Devices-and-Fleets)
- [Read events and resume from a cursor](https://github.com/joebeeson/notehub-client/wiki/Events-and-Cursors)
- [Build and combine query filters](https://github.com/joebeeson/notehub-client/wiki/Filters-and-Pagination)
- [Write notes and environment variables](https://github.com/joebeeson/notehub-client/wiki/Notes-and-Environment)
- [Call another documented API endpoint](https://github.com/joebeeson/notehub-client/wiki/Custom-API-Requests)

For exact method names, see the [operations reference](https://github.com/joebeeson/notehub-client/wiki/Operations-Reference). For the repository workflow, start with [contributing](https://github.com/joebeeson/notehub-client/wiki/Contributing).

## What this client provides

The package has named operations for common reads and writes, immutable query filters, and lazy iteration for device and event collections. Its generic `NotehubClient.request()` method can reach other documented endpoints beneath `/v1/`. Named read methods validate response envelopes and expose typed dictionaries; generic calls and write methods return recursive JSON values.

Named operation coverage is partial. Requests have a 30-second default timeout, do not follow redirects, and are not retried automatically. A successful write reports the API response and does not confirm a device has synchronized or applied the change.

This project is independent and is not affiliated with or endorsed by Blues Inc. Consult the [Notehub API reference](https://dev.blues.io/api-reference/notehub-api/) for current endpoint behavior, permissions, and request limits.
