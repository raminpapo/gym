# Documentation: tests/spaces/test_space.py

## File Metadata

- **Path**: `tests/spaces/test_space.py`
- **Type**: .py
- **Size**: 561 characters, 25 lines
- **Word Count**: 40 words

## Original Source

```python
from functools import partial

import pytest

from gym import Space
from gym.spaces import utils

TESTING_SPACE = Space()


@pytest.mark.parametrize(
    "func",
    [
        TESTING_SPACE.sample,
        partial(TESTING_SPACE.contains, None),
        partial(utils.flatdim, TESTING_SPACE),
        partial(utils.flatten, TESTING_SPACE, None),
        partial(utils.flatten_space, TESTING_SPACE),
        partial(utils.unflatten, TESTING_SPACE, None),
    ],
)
def test_not_implemented_errors(func):
    with pytest.raises(NotImplementedError):
        func()

```

## High-Level Overview

This file is located at `tests/spaces/test_space.py` and contains 25 lines of code.

## Detailed Python Analysis

### Functions (1)

- **test_not_implemented_errors**(func)

### Imports (4)

- from `functools` import partial
- import pytest
- from `gym` import Space
- from `gym.spaces` import utils


## Related Files

### Files in same directory:

- [test_multidiscrete.py](../tests/spaces/test_multidiscrete.py_docs.md)
- [__init__.py](../tests/spaces/__init__.py_docs.md)
- [test_box.py](../tests/spaces/test_box.py_docs.md)
- [test_sequence.py](../tests/spaces/test_sequence.py_docs.md)
- [test_discrete.py](../tests/spaces/test_discrete.py_docs.md)
- [test_text.py](../tests/spaces/test_text.py_docs.md)
- [test_graph.py](../tests/spaces/test_graph.py_docs.md)
- [test_multibinary.py](../tests/spaces/test_multibinary.py_docs.md)
- [test_utils.py](../tests/spaces/test_utils.py_docs.md)


## Tests and Usage

This appears to be a test file.

**Run with**: `pytest tests/spaces/test_space.py`

