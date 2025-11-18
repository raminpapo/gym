# Documentation: gym/envs/classic_control/utils.py

## File Metadata

- **Path**: `gym/envs/classic_control/utils.py`
- **Type**: .py
- **Size**: 1,415 characters, 47 lines
- **Word Count**: 178 words

## Original Source

```python
"""
Utility functions used for classic control environments.
"""

from typing import Optional, SupportsFloat, Tuple


def verify_number_and_cast(x: SupportsFloat) -> float:
    """Verify parameter is a single number and cast to a float."""
    try:
        x = float(x)
    except (ValueError, TypeError):
        raise ValueError(f"An option ({x}) could not be converted to a float.")
    return x


def maybe_parse_reset_bounds(
    options: Optional[dict], default_low: float, default_high: float
) -> Tuple[float, float]:
    """
    This function can be called during a reset() to customize the sampling
    ranges for setting the initial state distributions.

    Args:
      options: Options passed in to reset().
      default_low: Default lower limit to use, if none specified in options.
      default_high: Default upper limit to use, if none specified in options.

    Returns:
      Tuple of the lower and upper limits.
    """
    if options is None:
        return default_low, default_high

    low = options.get("low") if "low" in options else default_low
    high = options.get("high") if "high" in options else default_high

    # We expect only numerical inputs.
    low = verify_number_and_cast(low)
    high = verify_number_and_cast(high)
    if low > high:
        raise ValueError(
            f"Lower bound ({low}) must be lower than higher bound ({high})."
        )

    return low, high

```

## High-Level Overview

This file is located at `gym/envs/classic_control/utils.py` and contains 47 lines of code.

## Detailed Python Analysis

### Functions (2)

- **verify_number_and_cast**(x: SupportsFloat)
- **maybe_parse_reset_bounds**(
    options: Optional[dict], default_low: float, default_high: float
)

### Imports (1)

- from `typing` import Optional, SupportsFloat, Tuple

### Module Docstring

Utility functions used for classic control environments.


## Related Files

### Files in same directory:

- [acrobot.py](../gym/envs/classic_control/acrobot.py_docs.md)
- [__init__.py](../gym/envs/classic_control/__init__.py_docs.md)
- [continuous_mountain_car.py](../gym/envs/classic_control/continuous_mountain_car.py_docs.md)
- [mountain_car.py](../gym/envs/classic_control/mountain_car.py_docs.md)
- [cartpole.py](../gym/envs/classic_control/cartpole.py_docs.md)
- [pendulum.py](../gym/envs/classic_control/pendulum.py_docs.md)


## Tests and Usage

No test information available.

