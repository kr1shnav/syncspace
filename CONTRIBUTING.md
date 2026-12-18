# Contributing to SyncSpace

Thank you for your interest in SyncSpace. The project is currently being initialized, so early contributions should focus on clear design discussions, documentation, packaging, and small, well-tested changes.

## Before contributing

1. Check existing issues and pull requests.
2. Open an issue for significant changes so the design can be discussed first.
3. Keep changes focused and avoid adding runtime dependencies without a clear need.

## Local development

```bash
python -m venv .venv
python -m pip install -e ".[dev]"
pytest
```

Please add or update tests for behavior you introduce. Keep public APIs and documentation honest about what is implemented.

## Pull requests

Pull requests should include a concise description of the change, relevant tests, and any design or compatibility considerations. Automated checks must pass before merging.

By contributing, you agree that your work will be licensed under the Apache License 2.0.
