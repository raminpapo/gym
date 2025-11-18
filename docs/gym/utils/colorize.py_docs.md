# Documentation: gym/utils/colorize.py

## File Metadata

- **Path**: `gym/utils/colorize.py`
- **Type**: .py
- **Size**: 974 characters, 42 lines
- **Word Count**: 121 words

## Original Source

```python
"""A set of common utilities used within the environments.

These are not intended as API functions, and will not remain stable over time.
"""

color2num = dict(
    gray=30,
    red=31,
    green=32,
    yellow=33,
    blue=34,
    magenta=35,
    cyan=36,
    white=37,
    crimson=38,
)


def colorize(
    string: str, color: str, bold: bool = False, highlight: bool = False
) -> str:
    """Returns string surrounded by appropriate terminal colour codes to print colourised text.

    Args:
        string: The message to colourise
        color: Literal values are gray, red, green, yellow, blue, magenta, cyan, white, crimson
        bold: If to bold the string
        highlight: If to highlight the string

    Returns:
        Colourised string
    """
    attr = []
    num = color2num[color]
    if highlight:
        num += 10
    attr.append(str(num))
    if bold:
        attr.append("1")
    attrs = ";".join(attr)
    return f"\x1b[{attrs}m{string}\x1b[0m"

```

## High-Level Overview

This file is located at `gym/utils/colorize.py` and contains 42 lines of code.

## Detailed Python Analysis

### Functions (1)

- **colorize**(
    string: str, color: str, bold: bool = False, highlight: bool = False
)

### Module Docstring

A set of common utilities used within the environments.

These are not intended as API functions, and will not remain stable over time.


## Related Files

### Files in same directory:

- [seeding.py](../gym/utils/seeding.py_docs.md)
- [__init__.py](../gym/utils/__init__.py_docs.md)
- [env_checker.py](../gym/utils/env_checker.py_docs.md)
- [save_video.py](../gym/utils/save_video.py_docs.md)
- [passive_env_checker.py](../gym/utils/passive_env_checker.py_docs.md)
- [play.py](../gym/utils/play.py_docs.md)
- [ezpickle.py](../gym/utils/ezpickle.py_docs.md)
- [step_api_compatibility.py](../gym/utils/step_api_compatibility.py_docs.md)


## Tests and Usage

No test information available.

