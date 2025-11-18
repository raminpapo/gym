# Documentation: tests/spaces/test_discrete.py

## File Metadata

- **Path**: `tests/spaces/test_discrete.py`
- **Type**: .py
- **Size**: 1,167 characters, 41 lines
- **Word Count**: 124 words

## Original Source

```python
import numpy as np

from gym.spaces import Discrete


def test_space_legacy_pickling():
    """Test the legacy pickle of Discrete that is missing the `start` parameter."""
    legacy_state = {
        "shape": (
            1,
            2,
            3,
        ),
        "dtype": np.int64,
        "np_random": np.random.default_rng(),
        "n": 3,
    }
    space = Discrete(1)
    space.__setstate__(legacy_state)

    assert space.shape == legacy_state["shape"]
    assert space.np_random == legacy_state["np_random"]
    assert space.n == 3
    assert space.dtype == legacy_state["dtype"]

    # Test that start is missing
    assert "start" in space.__dict__
    del space.__dict__["start"]  # legacy did not include start param
    assert "start" not in space.__dict__

    space.__setstate__(legacy_state)
    assert space.start == 0


def test_sample_mask():
    space = Discrete(4, start=2)
    assert 2 <= space.sample() < 6
    assert space.sample(mask=np.array([0, 1, 0, 0], dtype=np.int8)) == 3
    assert space.sample(mask=np.array([0, 0, 0, 0], dtype=np.int8)) == 2
    assert space.sample(mask=np.array([0, 1, 0, 1], dtype=np.int8)) in [3, 5]

```

## High-Level Overview

This file is located at `tests/spaces/test_discrete.py` and contains 41 lines of code.

## Detailed Python Analysis

### Functions (2)

- **test_space_legacy_pickling**()
- **test_sample_mask**()

### Imports (2)

- import numpy as np
- from `gym.spaces` import Discrete

### Module Docstring

Test the legacy pickle of Discrete that is missing the `start` parameter.


## Related Files

### Files in same directory:

- [test_multidiscrete.py](../tests/spaces/test_multidiscrete.py_docs.md)
- [__init__.py](../tests/spaces/__init__.py_docs.md)
- [test_box.py](../tests/spaces/test_box.py_docs.md)
- [test_sequence.py](../tests/spaces/test_sequence.py_docs.md)
- [test_text.py](../tests/spaces/test_text.py_docs.md)
- [test_space.py](../tests/spaces/test_space.py_docs.md)
- [test_graph.py](../tests/spaces/test_graph.py_docs.md)
- [test_multibinary.py](../tests/spaces/test_multibinary.py_docs.md)
- [test_utils.py](../tests/spaces/test_utils.py_docs.md)


## Tests and Usage

This appears to be a test file.

**Run with**: `pytest tests/spaces/test_discrete.py`

