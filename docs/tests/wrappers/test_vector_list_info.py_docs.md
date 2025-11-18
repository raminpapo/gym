# Documentation: tests/wrappers/test_vector_list_info.py

## File Metadata

- **Path**: `tests/wrappers/test_vector_list_info.py`
- **Type**: .py
- **Size**: 2,090 characters, 59 lines
- **Word Count**: 163 words

## Original Source

```python
import pytest

import gym
from gym.wrappers import RecordEpisodeStatistics, VectorListInfo

ENV_ID = "CartPole-v1"
NUM_ENVS = 3
ENV_STEPS = 50
SEED = 42


def test_usage_in_vector_env():
    env = gym.make(ENV_ID, disable_env_checker=True)
    vector_env = gym.vector.make(ENV_ID, num_envs=NUM_ENVS, disable_env_checker=True)

    VectorListInfo(vector_env)

    with pytest.raises(AssertionError):
        VectorListInfo(env)


def test_info_to_list():
    env_to_wrap = gym.vector.make(ENV_ID, num_envs=NUM_ENVS, disable_env_checker=True)
    wrapped_env = VectorListInfo(env_to_wrap)
    wrapped_env.action_space.seed(SEED)
    _, info = wrapped_env.reset(seed=SEED)
    assert isinstance(info, list)
    assert len(info) == NUM_ENVS

    for _ in range(ENV_STEPS):
        action = wrapped_env.action_space.sample()
        _, _, terminateds, truncateds, list_info = wrapped_env.step(action)
        for i, (terminated, truncated) in enumerate(zip(terminateds, truncateds)):
            if terminated or truncated:
                assert "final_observation" in list_info[i]
            else:
                assert "final_observation" not in list_info[i]


def test_info_to_list_statistics():
    env_to_wrap = gym.vector.make(ENV_ID, num_envs=NUM_ENVS, disable_env_checker=True)
    wrapped_env = VectorListInfo(RecordEpisodeStatistics(env_to_wrap))
    _, info = wrapped_env.reset(seed=SEED)
    wrapped_env.action_space.seed(SEED)
    assert isinstance(info, list)
    assert len(info) == NUM_ENVS

    for _ in range(ENV_STEPS):
        action = wrapped_env.action_space.sample()
        _, _, terminateds, truncateds, list_info = wrapped_env.step(action)
        for i, (terminated, truncated) in enumerate(zip(terminateds, truncateds)):
            if terminated or truncated:
                assert "episode" in list_info[i]
                for stats in ["r", "l", "t"]:
                    assert stats in list_info[i]["episode"]
                    assert isinstance(list_info[i]["episode"][stats], float)
            else:
                assert "episode" not in list_info[i]

```

## High-Level Overview

This file is located at `tests/wrappers/test_vector_list_info.py` and contains 59 lines of code.

## Detailed Python Analysis

### Functions (3)

- **test_usage_in_vector_env**()
- **test_info_to_list**()
- **test_info_to_list_statistics**()

### Imports (3)

- import pytest
- import gym
- from `gym.wrappers` import RecordEpisodeStatistics, VectorListInfo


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

**Run with**: `pytest tests/wrappers/test_vector_list_info.py`

