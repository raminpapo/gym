# Documentation: gym/envs/toy_text/utils.py

## File Metadata

- **Path**: `gym/envs/toy_text/utils.py`
- **Type**: .py
- **Size**: 295 characters, 9 lines
- **Word Count**: 28 words

## Original Source

```python
import numpy as np


def categorical_sample(prob_n, np_random: np.random.Generator):
    """Sample from categorical distribution where each row specifies class probabilities."""
    prob_n = np.asarray(prob_n)
    csprob_n = np.cumsum(prob_n)
    return np.argmax(csprob_n > np_random.random())

```

## High-Level Overview

This file is located at `gym/envs/toy_text/utils.py` and contains 9 lines of code.

## Detailed Python Analysis

### Functions (1)

- **categorical_sample**(prob_n, np_random: np.random.Generator)

### Imports (1)

- import numpy as np

### Module Docstring

Sample from categorical distribution where each row specifies class probabilities.


## Related Files

### Files in same directory:

- [__init__.py](../gym/envs/toy_text/__init__.py_docs.md)
- [blackjack.py](../gym/envs/toy_text/blackjack.py_docs.md)
- [cliffwalking.py](../gym/envs/toy_text/cliffwalking.py_docs.md)
- [taxi.py](../gym/envs/toy_text/taxi.py_docs.md)
- [frozen_lake.py](../gym/envs/toy_text/frozen_lake.py_docs.md)


## Tests and Usage

No test information available.

