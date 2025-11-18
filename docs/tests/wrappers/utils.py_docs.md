# Documentation: tests/wrappers/utils.py

## File Metadata

- **Path**: `tests/wrappers/utils.py`
- **Type**: .py
- **Size**: 257 characters, 10 lines
- **Word Count**: 22 words

## Original Source

```python
import gym


def has_wrapper(wrapped_env: gym.Env, wrapper_type: type) -> bool:
    while isinstance(wrapped_env, gym.Wrapper):
        if isinstance(wrapped_env, wrapper_type):
            return True
        wrapped_env = wrapped_env.env
    return False

```

## High-Level Overview

This file is located at `tests/wrappers/utils.py` and contains 10 lines of code.

## Detailed Python Analysis

### Functions (1)

- **has_wrapper**(wrapped_env: gym.Env, wrapper_type: type)

### Imports (1)

- import gym


## Related Files

### Files in same directory:

- [test_frame_stack.py](../tests/wrappers/test_frame_stack.py_docs.md)
- [test_pixel_observation.py](../tests/wrappers/test_pixel_observation.py_docs.md)
- [test_resize_observation.py](../tests/wrappers/test_resize_observation.py_docs.md)
- [test_transform_reward.py](../tests/wrappers/test_transform_reward.py_docs.md)
- [__init__.py](../tests/wrappers/__init__.py_docs.md)
- [test_normalize.py](../tests/wrappers/test_normalize.py_docs.md)
- [test_filter_observation.py](../tests/wrappers/test_filter_observation.py_docs.md)
- [test_autoreset.py](../tests/wrappers/test_autoreset.py_docs.md)
- [test_time_limit.py](../tests/wrappers/test_time_limit.py_docs.md)
- [test_video_recorder.py](../tests/wrappers/test_video_recorder.py_docs.md)


## Tests and Usage

No test information available.

