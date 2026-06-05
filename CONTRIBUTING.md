# Contributing to mcp-quickserve

Thanks for your interest in contributing! This document describes how to get
set up and the conventions we follow.

## Getting started

1. Fork the repository and clone your fork.
2. Create a virtual environment and install the package in editable mode:

   ```bash
   python -m venv .venv
   source .venv/bin/activate   # On Windows: .venv\Scripts\activate
   python -m pip install --upgrade pip
   pip install -e .
   pip install pytest
   ```

   The project targets Python 3.10+ and depends on `pydantic>=2.0` and
   `aiohttp>=3.9` (see `requirements.txt`).

## Development workflow

1. Create a feature branch off `main`:

   ```bash
   git checkout -b my-feature
   ```

2. Make your changes. Keep them focused and try to add or update tests in the
   `tests/` directory when you change behavior.

3. Run the test suite locally before opening a pull request:

   ```bash
   pytest tests/ -v
   ```

   The CI workflow (`.github/workflows/tests.yml`) runs the same suite against
   Python 3.10, 3.11, and 3.12, so making sure tests pass locally will save a
   round trip.

## Pull requests

- Keep pull requests small and scoped to a single concern.
- Write a clear title and description explaining the motivation for the change.
- Ensure all CI checks pass.
- Reference any related issues in the description.

## Reporting issues

If you find a bug or have a feature request, please open an issue describing:

- What you expected to happen.
- What actually happened.
- Steps to reproduce, including your Python version and OS.

## Code style

- Follow standard PEP 8 conventions.
- Prefer clear, descriptive names and small, focused functions.
- Add docstrings to public functions and classes.

## License

By contributing, you agree that your contributions will be licensed under the
same license as this project (see the `LICENSE` file).
