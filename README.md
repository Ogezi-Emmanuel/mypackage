# mypackage

A minimal, example Python package that provides a simple utility function to return the top N numbers from a list in descending order. This project is structured as a standard installable Python package and includes a small test suite.

## Features

- Utility function to get the top N values from a list: `top_n`
- Easy to install via `pip`
- Basic tests using `pytest`

## Project structure

```
mypackage/
├── mypackage/
│   ├── __init__.py
│   └── myModule.py
├── setup.py
└── tests/
    └── test.py
```

## Installation

Prerequisites:
- Python 3.8+ (any modern CPython should work)

Install in editable mode during development:

```bash
pip install -e .
```

This will install the package named `mypackage` along with its dependencies.

Note: The current `setup.py` declares a dependency on `numpy`. Even though the example function does not require NumPy, it will be installed during package installation.

## Usage

After installation, you can import and use `top_n`:

```python
from mypackage.myModule import top_n

result = top_n([8, 3, 2, 7, 4], 3)
print(result)  # [8, 7, 4]
```

## API reference

### `top_n(items, n)`
Returns the top `n` items from the input list in descending order.

- Parameters:
  - `items` (list of numbers): The list of numeric values. The function sorts the list to compute the result.
  - `n` (int): The number of top items to return.
- Returns:
  - `list`: The top `n` items in descending order.
- Example:
  ```python
  top_n([10, 1, 12, 9, 2], 2)  # [12, 10]
  ```
- Important note: The current implementation performs an in-place sort on the `items` list before slicing, so the input list will be mutated.

## Running tests

This project includes a small test suite. To run the tests, install `pytest` and then run:

```bash
pip install pytest
pytest
```

You should see the tests in `tests/test.py` pass.

## Packaging and distribution

This project uses a classic `setup.py`. The long description for the package is read from this README.

To build distributions:

```bash
# Option 1: using setuptools directly
python setup.py sdist bdist_wheel

# Option 2: using the PEP 517 build frontend
pip install build
python -m build
```

To install the built wheel or source distribution, use `pip install <path-to-file>`.

## Configuration and metadata

- Package name: `mypackage`
- Version: `0.1`
- License: MIT
- Author and repository fields in `setup.py` are placeholders. Update `url`, `author`, and `author_email` before publishing.

## License

This project is licensed under the MIT License. See the `license` field in `setup.py` for details.

## Contributing

- Fork the repository (or work on your local clone)
- Make changes in a feature branch
- Add/adjust tests where applicable
- Run `pytest` and ensure all tests pass
- Open a pull request