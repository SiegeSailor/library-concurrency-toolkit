# Concurrency Toolkit

[![tests](https://github.com/SiegeSailor/library-concurrency-toolkit/actions/workflows/ci.yml/badge.svg)](https://github.com/SiegeSailor/library-concurrency-toolkit/actions/workflows/ci.yml)

A Python class wrapper for running multiple tasks concurrently, with error handling and logging built in.

> [!note]
> The wrapper is not written yet. The package holds only the example module that [PyScaffold](https://pyscaffold.org/) generates.

## Overview

The project is set up for packaging, testing, and documentation:

- [`docs/`](./docs/): The Sphinx documentation
- [`src/siegesailor/concurrency_toolkit/`](./src/siegesailor/concurrency_toolkit/): The package
- [`tests/`](./tests/): The tests, run with pytest

## Installation

The package needs [Python](https://www.python.org/) `>= 3.10` and is not on PyPI, so install it from a clone:

```shell
git clone https://github.com/SiegeSailor/library-concurrency-toolkit.git
cd library-concurrency-toolkit
pip install -e ".[testing]"
```

## Usage

Run the tests to check the installation:

```shell
pytest
```

## Documentation

[`CONTRIBUTING.rst`](./CONTRIBUTING.rst) explains how to work on the project, including the pre-commit hooks it uses.

## License

This repository is released under the [MIT](./LICENSE.txt) license.
