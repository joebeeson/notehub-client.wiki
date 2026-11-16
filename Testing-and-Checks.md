# Testing and checks

The default pytest run covers local tests and package doctests. Remote end-to-end tests are not part of the current suite; `tests/README.md` reserves a future `tests/e2e/` area for explicitly marked, opt-in checks.

## Common commands

```console
just pytest
just ruff check
just ruff format --check
just pyrefly check
just bandit
just vulture
just prek run --all-files
uv build
```

`just sync` installs the configured dependency groups and optional extras. The justfile provides `pytest`, `ruff`, `pyrefly`, `prek`, `sync`, `init`, and `run` recipes; it does not define `install`, `check`, or `build` recipes.

## What the checks cover

- `pytest` runs unit tests and doctests with coverage. Pytest excludes tests marked `e2e` by default.
- Ruff checks lint rules and formatting.
- Pyrefly checks both `src/` and `tests/`.
- Bandit checks source code for common security issues; Vulture checks for unused code.
- `prek` runs file hygiene, Ruff, Pyrefly, Bandit, and Vulture hooks for staged Python changes. It does not run pytest.
- `uv build` builds the wheel and source distribution.

GitHub Actions runs pytest, Ruff lint, Ruff format, Pyrefly, Bandit, Vulture, and `uv build` on Python 3.11 through 3.14. Keep the local commands aligned with [CI](https://github.com/joebeeson/notehub-client/blob/main/.github/workflows/ci.yml) and [.pre-commit-config.yaml](https://github.com/joebeeson/notehub-client/blob/main/.pre-commit-config.yaml).

## Test organization

Put focused tests under `tests/unit/` beside the nearest domain directory. Use parametrization when cases share the same behavior and assertion, and keep fixtures at the narrowest common scope. Async tests use `pytest.mark.asyncio`; marker names are validated strictly. See [`tests/README.md`](https://github.com/joebeeson/notehub-client/blob/main/tests/README.md) for file-backed data and doctest conventions.
