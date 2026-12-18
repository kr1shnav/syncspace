# SyncSpace

SyncSpace is an open-source, offline-first data synchronization engine for applications that need to keep data available across multiple devices when connectivity is unreliable or unavailable.

The project is at the repository-initialization stage. The current codebase contains packaging, documentation, and test scaffolding only; synchronization behavior has not been implemented yet.

## Goals

- Provide a modular foundation for future synchronization capabilities.
- Support applications that may operate offline and reconnect later.
- Keep the core project small, well-tested, and independent of unnecessary runtime dependencies.
- Make future protocol, storage, conflict-resolution, and transport components easy to evolve independently.

## Project status

SyncSpace is not ready for production use. There is no synchronization engine, persistence layer, transport integration, or conflict-resolution implementation yet.

## Development setup

SyncSpace targets modern Python 3.10 and newer.

```bash
python -m venv .venv
python -m pip install -e ".[dev]"
pytest
```

## Repository layout

```text
src/syncspace/     Python package
tests/             pytest test suite
.github/           GitHub contribution configuration
```

## Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening an issue or pull request.

## License

SyncSpace is licensed under the Apache License 2.0. See [LICENSE](LICENSE).
