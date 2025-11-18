# Documentation: tests/wrappers/test_transform_observation.py

## File Metadata

- **Path**: `tests/wrappers/test_transform_observation.py`
- **Type**: .py
- **Size**: 1,085 characters, 36 lines
- **Word Count**: 85 words

## Original Source

```python
import numpy as np
import pytest

import gym
from gym.wrappers import TransformObservation


@pytest.mark.parametrize("env_id", ["CartPole-v1", "Pendulum-v1"])
def test_transform_observation(env_id):
    def affine_transform(x):
        return 3 * x + 2

    env = gym.make(env_id, disable_env_checker=True)
    wrapped_env = TransformObservation(
        gym.make(env_id, disable_env_checker=True), lambda obs: affine_transform(obs)
    )

    obs, info = env.reset(seed=0)
    wrapped_obs, wrapped_obs_info = wrapped_env.reset(seed=0)
    assert np.allclose(wrapped_obs, affine_transform(obs))
    assert isinstance(wrapped_obs_info, dict)

    action = env.action_space.sample()
    obs, reward, terminated, truncated, _ = env.step(action)
    (
        wrapped_obs,
        wrapped_reward,
        wrapped_terminated,
        wrapped_truncated,
        _,
    ) = wrapped_env.step(action)
    assert np.allclose(wrapped_obs, affine_transform(obs))
    assert np.allclose(wrapped_reward, reward)
    assert wrapped_terminated == terminated
    assert wrapped_truncated == truncated

```

## High-Level Overview

This file is located at `tests/wrappers/test_transform_observation.py` and contains 36 lines of code.

## Detailed Python Analysis

### Functions (2)

- **test_transform_observation**(env_id)
- **affine_transform**(x)

### Imports (4)

- import numpy as np
- import pytest
- import gym
- from `gym.wrappers` import TransformObservation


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

**Run with**: `pytest tests/wrappers/test_transform_observation.py`

