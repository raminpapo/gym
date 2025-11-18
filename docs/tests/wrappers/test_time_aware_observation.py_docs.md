# Documentation: tests/wrappers/test_time_aware_observation.py

## File Metadata

- **Path**: `tests/wrappers/test_time_aware_observation.py`
- **Type**: .py
- **Size**: 1,277 characters, 37 lines
- **Word Count**: 118 words

## Original Source

```python
import pytest

import gym
from gym import spaces
from gym.wrappers import TimeAwareObservation


@pytest.mark.parametrize("env_id", ["CartPole-v1", "Pendulum-v1"])
def test_time_aware_observation(env_id):
    env = gym.make(env_id, disable_env_checker=True)
    wrapped_env = TimeAwareObservation(env)

    assert isinstance(env.observation_space, spaces.Box)
    assert isinstance(wrapped_env.observation_space, spaces.Box)
    assert wrapped_env.observation_space.shape[0] == env.observation_space.shape[0] + 1

    obs, info = env.reset()
    wrapped_obs, wrapped_obs_info = wrapped_env.reset()
    assert wrapped_env.t == 0.0
    assert wrapped_obs[-1] == 0.0
    assert wrapped_obs.shape[0] == obs.shape[0] + 1

    wrapped_obs, _, _, _, _ = wrapped_env.step(env.action_space.sample())
    assert wrapped_env.t == 1.0
    assert wrapped_obs[-1] == 1.0
    assert wrapped_obs.shape[0] == obs.shape[0] + 1

    wrapped_obs, _, _, _, _ = wrapped_env.step(env.action_space.sample())
    assert wrapped_env.t == 2.0
    assert wrapped_obs[-1] == 2.0
    assert wrapped_obs.shape[0] == obs.shape[0] + 1

    wrapped_obs, wrapped_obs_info = wrapped_env.reset()
    assert wrapped_env.t == 0.0
    assert wrapped_obs[-1] == 0.0
    assert wrapped_obs.shape[0] == obs.shape[0] + 1

```

## High-Level Overview

This file is located at `tests/wrappers/test_time_aware_observation.py` and contains 37 lines of code.

## Detailed Python Analysis

### Functions (1)

- **test_time_aware_observation**(env_id)

### Imports (4)

- import pytest
- import gym
- from `gym` import spaces
- from `gym.wrappers` import TimeAwareObservation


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

**Run with**: `pytest tests/wrappers/test_time_aware_observation.py`

