# Documentation: gym/utils/__init__.py

## File Metadata

- **Path**: `gym/utils/__init__.py`
- **Type**: .py
- **Size**: 420 characters, 11 lines
- **Word Count**: 63 words

## Original Source

```python
"""A set of common utilities used within the environments.

These are not intended as API functions, and will not remain stable over time.
"""

# These submodules should not have any import-time dependencies.
# We want this since we use `utils` during our import-time sanity checks
# that verify that our dependencies are actually present.
from gym.utils.colorize import colorize
from gym.utils.ezpickle import EzPickle

```

## High-Level Overview

This file is located at `gym/utils/__init__.py` and contains 11 lines of code.

## Detailed Python Analysis

### Imports (2)

- from `gym.utils.colorize` import colorize
- from `gym.utils.ezpickle` import EzPickle

### Module Docstring

A set of common utilities used within the environments.

These are not intended as API functions, and will not remain stable over time.


## Related Files

### Files in same directory:

- [seeding.py](../gym/utils/seeding.py_docs.md)
- [env_checker.py](../gym/utils/env_checker.py_docs.md)
- [save_video.py](../gym/utils/save_video.py_docs.md)
- [passive_env_checker.py](../gym/utils/passive_env_checker.py_docs.md)
- [colorize.py](../gym/utils/colorize.py_docs.md)
- [play.py](../gym/utils/play.py_docs.md)
- [ezpickle.py](../gym/utils/ezpickle.py_docs.md)
- [step_api_compatibility.py](../gym/utils/step_api_compatibility.py_docs.md)


## Tests and Usage

No test information available.

