# Documentation: tests/spaces/test_multibinary.py

## File Metadata

- **Path**: `tests/spaces/test_multibinary.py`
- **Type**: .py
- **Size**: 603 characters, 20 lines
- **Word Count**: 81 words

## Original Source

```python
import numpy as np

from gym.spaces import MultiBinary


def test_sample():
    space = MultiBinary(4)

    sample = space.sample(mask=np.array([0, 0, 1, 1], dtype=np.int8))
    assert np.all(sample == [0, 0, 1, 1])

    sample = space.sample(mask=np.array([0, 1, 2, 2], dtype=np.int8))
    assert sample[0] == 0 and sample[1] == 1
    assert sample[2] == 0 or sample[2] == 1
    assert sample[3] == 0 or sample[3] == 1

    space = MultiBinary(np.array([2, 3]))
    sample = space.sample(mask=np.array([[0, 0, 0], [1, 1, 1]], dtype=np.int8))
    assert np.all(sample == [[0, 0, 0], [1, 1, 1]]), sample

```

## High-Level Overview

This file is located at `tests/spaces/test_multibinary.py` and contains 20 lines of code.

## Detailed Python Analysis

### Functions (1)

- **test_sample**()

### Imports (2)

- import numpy as np
- from `gym.spaces` import MultiBinary


## Related Files

### Files in same directory:

- [test_multidiscrete.py](../tests/spaces/test_multidiscrete.py_docs.md)
- [__init__.py](../tests/spaces/__init__.py_docs.md)
- [test_box.py](../tests/spaces/test_box.py_docs.md)
- [test_sequence.py](../tests/spaces/test_sequence.py_docs.md)
- [test_discrete.py](../tests/spaces/test_discrete.py_docs.md)
- [test_text.py](../tests/spaces/test_text.py_docs.md)
- [test_space.py](../tests/spaces/test_space.py_docs.md)
- [test_graph.py](../tests/spaces/test_graph.py_docs.md)
- [test_utils.py](../tests/spaces/test_utils.py_docs.md)


## Tests and Usage

This appears to be a test file.

**Run with**: `pytest tests/spaces/test_multibinary.py`

