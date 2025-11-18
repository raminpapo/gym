# Documentation: tests/wrappers/test_gray_scale_observation.py

## File Metadata

- **Path**: `tests/wrappers/test_gray_scale_observation.py`
- **Type**: .py
- **Size**: 920 characters, 27 lines
- **Word Count**: 65 words

## Original Source

```python
import pytest

import gym
from gym import spaces
from gym.wrappers import GrayScaleObservation


@pytest.mark.parametrize("env_id", ["CarRacing-v2"])
@pytest.mark.parametrize("keep_dim", [True, False])
def test_gray_scale_observation(env_id, keep_dim):
    rgb_env = gym.make(env_id, disable_env_checker=True)

    assert isinstance(rgb_env.observation_space, spaces.Box)
    assert len(rgb_env.observation_space.shape) == 3
    assert rgb_env.observation_space.shape[-1] == 3

    wrapped_env = GrayScaleObservation(rgb_env, keep_dim=keep_dim)
    assert isinstance(wrapped_env.observation_space, spaces.Box)
    if keep_dim:
        assert len(wrapped_env.observation_space.shape) == 3
        assert wrapped_env.observation_space.shape[-1] == 1
    else:
        assert len(wrapped_env.observation_space.shape) == 2

    wrapped_obs, info = wrapped_env.reset()
    assert wrapped_obs in wrapped_env.observation_space

```

## High-Level Overview

This file is located at `tests/wrappers/test_gray_scale_observation.py` and contains 27 lines of code.

## Detailed Python Analysis

### Functions (1)

- **test_gray_scale_observation**(env_id, keep_dim)

### Imports (4)

- import pytest
- import gym
- from `gym` import spaces
- from `gym.wrappers` import GrayScaleObservation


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

This appears to be a test file.

**Run with**: `pytest tests/wrappers/test_gray_scale_observation.py`

