# Documentation: tests/wrappers/test_order_enforcing.py

## File Metadata

- **Path**: `tests/wrappers/test_order_enforcing.py`
- **Type**: .py
- **Size**: 1,786 characters, 46 lines
- **Word Count**: 171 words

## Original Source

```python
import pytest

import gym
from gym.envs.classic_control import CartPoleEnv
from gym.error import ResetNeeded
from gym.wrappers import OrderEnforcing
from tests.envs.utils import all_testing_env_specs
from tests.wrappers.utils import has_wrapper


@pytest.mark.parametrize(
    "spec", all_testing_env_specs, ids=[spec.id for spec in all_testing_env_specs]
)
def test_gym_make_order_enforcing(spec):
    """Checks that gym.make wrappers the environment with the OrderEnforcing wrapper."""
    env = gym.make(spec.id, disable_env_checker=True)

    assert has_wrapper(env, OrderEnforcing)


def test_order_enforcing():
    """Checks that the order enforcing works as expected, raising an error before reset is called and not after."""
    # The reason for not using gym.make is that all environments are by default wrapped in the order enforcing wrapper
    env = CartPoleEnv(render_mode="rgb_array_list")
    assert not has_wrapper(env, OrderEnforcing)

    # Assert that the order enforcing works for step and render before reset
    order_enforced_env = OrderEnforcing(env)
    assert order_enforced_env.has_reset is False
    with pytest.raises(ResetNeeded):
        order_enforced_env.step(0)
    with pytest.raises(ResetNeeded):
        order_enforced_env.render()
    assert order_enforced_env.has_reset is False

    # Assert that the Assertion errors are not raised after reset
    order_enforced_env.reset()
    assert order_enforced_env.has_reset is True
    order_enforced_env.step(0)
    order_enforced_env.render()

    # Assert that with disable_render_order_enforcing works, the environment has already been reset
    env = CartPoleEnv(render_mode="rgb_array_list")
    env = OrderEnforcing(env, disable_render_order_enforcing=True)
    env.render()  # no assertion error

```

## High-Level Overview

This file is located at `tests/wrappers/test_order_enforcing.py` and contains 46 lines of code.

## Detailed Python Analysis

### Functions (2)

- **test_gym_make_order_enforcing**(spec)
- **test_order_enforcing**()

### Imports (7)

- import pytest
- import gym
- from `gym.envs.classic_control` import CartPoleEnv
- from `gym.error` import ResetNeeded
- from `gym.wrappers` import OrderEnforcing
- from `tests.envs.utils` import all_testing_env_specs
- from `tests.wrappers.utils` import has_wrapper

### Module Docstring

Checks that gym.make wrappers the environment with the OrderEnforcing wrapper.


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

**Run with**: `pytest tests/wrappers/test_order_enforcing.py`

