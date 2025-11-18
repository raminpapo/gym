# Documentation: gym/utils/seeding.py

## File Metadata

- **Path**: `gym/utils/seeding.py`
- **Type**: .py
- **Size**: 911 characters, 31 lines
- **Word Count**: 113 words

## Original Source

```python
"""Set of random number generator functions: seeding, generator, hashing seeds."""
from typing import Any, Optional, Tuple

import numpy as np

from gym import error


def np_random(seed: Optional[int] = None) -> Tuple[np.random.Generator, Any]:
    """Generates a random number generator from the seed and returns the Generator and seed.

    Args:
        seed: The seed used to create the generator

    Returns:
        The generator and resulting seed

    Raises:
        Error: Seed must be a non-negative integer or omitted
    """
    if seed is not None and not (isinstance(seed, int) and 0 <= seed):
        raise error.Error(f"Seed must be a non-negative integer or omitted, not {seed}")

    seed_seq = np.random.SeedSequence(seed)
    np_seed = seed_seq.entropy
    rng = RandomNumberGenerator(np.random.PCG64(seed_seq))
    return rng, np_seed


RNG = RandomNumberGenerator = np.random.Generator

```

## High-Level Overview

This file is located at `gym/utils/seeding.py` and contains 31 lines of code.

## Detailed Python Analysis

### Functions (1)

- **np_random**(seed: Optional[int] = None)

### Imports (3)

- from `typing` import Any, Optional, Tuple
- import numpy as np
- from `gym` import error

### Module Docstring

Set of random number generator functions: seeding, generator, hashing seeds.


## Related Files

### Files in same directory:

- [__init__.py](../gym/utils/__init__.py_docs.md)
- [env_checker.py](../gym/utils/env_checker.py_docs.md)
- [save_video.py](../gym/utils/save_video.py_docs.md)
- [passive_env_checker.py](../gym/utils/passive_env_checker.py_docs.md)
- [colorize.py](../gym/utils/colorize.py_docs.md)
- [play.py](../gym/utils/play.py_docs.md)
- [ezpickle.py](../gym/utils/ezpickle.py_docs.md)
- [step_api_compatibility.py](../gym/utils/step_api_compatibility.py_docs.md)


## Tests and Usage

No test information available.

