# ft_package

A simple Python package that provides a function to count the occurrences of an element in a list.

## Description

`ft_package` is a small Python package created as an introduction to Python package creation and distribution.

It contains one function:

- `count_in_list(lst, item)`: returns the number of times `item` appears in `lst`.

## Requirements

- Python 3.10 or higher
- pip

## Installation

### Build the package

First, install the `build` tool:

```bash
pip install build
```

Then, from the root directory of the project, build the package:

```bash
python3.10 -m build
```

This command generates two distribution files in the `dist/` directory:

- `ft_package-0.0.1.tar.gz`
- `ft_package-0.0.1-py3-none-any.whl`

### Install the package

The package can be installed using either of the following commands:

```bash
pip install ./dist/ft_package-0.0.1.tar.gz
```

or

```bash
pip install ./dist/ft_package-0.0.1-py3-none-any.whl
```

Both commands should work.

### Verify the installation

To check that the package is installed, run:

```bash
pip list
pip show -v ft_package
```

## Usage

Import `count_in_list` from the package:

```python
from ft_package import count_in_list

my_list = ["toto", "tata", "toto"]

print(count_in_list(my_list, "toto"))  # Output: 2
print(count_in_list(my_list, "tutu"))  # Output: 0
```

## Project structure

```text
ex09/
├── ft_package/
│   ├── __init__.py
│   └── count.py
├── LICENSE
├── README.md
└── pyproject.toml
```

## Package information

| Field | Value |
|---|---|
| Package name | ft_package |
| Version | 0.0.1 |
| Description | A sample test package |
| License | MIT |
| Python | >= 3.10 |

## License

This project is licensed under the MIT License. See the `LICENSE` file for details.
