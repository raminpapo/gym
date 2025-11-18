# Documentation: tests/utils/test_seeding.py

## File Metadata

- **Path**: `tests/utils/test_seeding.py`
- **Type**: .py
- **Size**: 721 characters, 31 lines
- **Word Count**: 72 words

## Original Source

```python
import pickle

from gym import error
from gym.utils import seeding


def test_invalid_seeds():
    for seed in [-1, "test"]:
        try:
            seeding.np_random(seed)
        except error.Error:
            pass
        else:
            assert False, f"Invalid seed {seed} passed validation"


def test_valid_seeds():
    for seed in [0, 1]:
        random, seed1 = seeding.np_random(seed)
        assert seed == seed1


def test_rng_pickle():
    rng, _ = seeding.np_random(seed=0)
    pickled = pickle.dumps(rng)
    rng2 = pickle.loads(pickled)
    assert isinstance(
        rng2, seeding.RandomNumberGenerator
    ), "Unpickled object is not a RandomNumberGenerator"
    assert rng.random() == rng2.random()

```

## High-Level Overview

This file is located at `tests/utils/test_seeding.py` and contains 31 lines of code.

## Detailed Python Analysis

### Functions (3)

- **test_invalid_seeds**()
- **test_valid_seeds**()
- **test_rng_pickle**()

### Imports (3)

- import pickle
- from `gym` import error
- from `gym.utils` import seeding


## Related Files

### Files in same directory:

- [test_step_api_compatibility.py](../tests/utils/test_step_api_compatibility.py_docs.md)
- [__init__.py](../tests/utils/__init__.py_docs.md)
- [test_play.py](../tests/utils/test_play.py_docs.md)
- [test_save_video.py](../tests/utils/test_save_video.py_docs.md)
- [test_passive_env_checker.py](../tests/utils/test_passive_env_checker.py_docs.md)
- [test_env_checker.py](../tests/utils/test_env_checker.py_docs.md)


## Tests and Usage

This appears to be a test file.

**Run with**: `pytest tests/utils/test_seeding.py`

