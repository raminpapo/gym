# Documentation: tests/spaces/test_text.py

## File Metadata

- **Path**: `tests/spaces/test_text.py`
- **Type**: .py
- **Size**: 1,091 characters, 42 lines
- **Word Count**: 125 words

## Original Source

```python
import re

import numpy as np
import pytest

from gym.spaces import Text


def test_sample_mask():
    space = Text(min_length=1, max_length=5)

    # Test the sample length
    sample = space.sample(mask=(3, None))
    assert sample in space
    assert len(sample) == 3

    sample = space.sample(mask=None)
    assert sample in space
    assert 1 <= len(sample) <= 5

    with pytest.raises(
        ValueError,
        match=re.escape(
            "Trying to sample with a minimum length > 0 (1) but the character mask is all zero meaning that no character could be sampled."
        ),
    ):
        space.sample(mask=(3, np.zeros(len(space.character_set), dtype=np.int8)))

    space = Text(min_length=0, max_length=5)
    sample = space.sample(
        mask=(None, np.zeros(len(space.character_set), dtype=np.int8))
    )
    assert sample in space
    assert sample == ""

    # Test the sample characters
    space = Text(max_length=5, charset="abcd")

    sample = space.sample(mask=(3, np.array([0, 1, 0, 0], dtype=np.int8)))
    assert sample in space
    assert sample == "bbb"

```

## High-Level Overview

This file is located at `tests/spaces/test_text.py` and contains 42 lines of code.

## Detailed Python Analysis

### Functions (1)

- **test_sample_mask**()

### Imports (4)

- import re
- import numpy as np
- import pytest
- from `gym.spaces` import Text


## Related Files

### Files in same directory:

- [test_multidiscrete.py](../tests/spaces/test_multidiscrete.py_docs.md)
- [__init__.py](../tests/spaces/__init__.py_docs.md)
- [test_box.py](../tests/spaces/test_box.py_docs.md)
- [test_sequence.py](../tests/spaces/test_sequence.py_docs.md)
- [test_discrete.py](../tests/spaces/test_discrete.py_docs.md)
- [test_space.py](../tests/spaces/test_space.py_docs.md)
- [test_graph.py](../tests/spaces/test_graph.py_docs.md)
- [test_multibinary.py](../tests/spaces/test_multibinary.py_docs.md)
- [test_utils.py](../tests/spaces/test_utils.py_docs.md)


## Tests and Usage

This appears to be a test file.

**Run with**: `pytest tests/spaces/test_text.py`

