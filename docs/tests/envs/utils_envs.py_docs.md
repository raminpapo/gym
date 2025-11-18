# Documentation: tests/envs/utils_envs.py

## File Metadata

- **Path**: `tests/envs/utils_envs.py`
- **Type**: .py
- **Size**: 1,382 characters, 50 lines
- **Word Count**: 122 words

## Original Source

```python
import gym


class RegisterDuringMakeEnv(gym.Env):
    """Used in `test_registration.py` to check if `env.make` can import and register an env"""

    def __init__(self):
        self.action_space = gym.spaces.Discrete(1)
        self.observation_space = gym.spaces.Discrete(1)


class ArgumentEnv(gym.Env):
    observation_space = gym.spaces.Box(low=-1, high=1, shape=(1,))
    action_space = gym.spaces.Box(low=-1, high=1, shape=(1,))

    def __init__(self, arg1, arg2, arg3):
        self.arg1 = arg1
        self.arg2 = arg2
        self.arg3 = arg3


# Environments to test render_mode
class NoHuman(gym.Env):
    """Environment that does not have human-rendering."""

    metadata = {"render_modes": ["rgb_array_list"], "render_fps": 4}

    def __init__(self, render_mode=None):
        assert render_mode in self.metadata["render_modes"]
        self.render_mode = render_mode


class NoHumanOldAPI(gym.Env):
    """Environment that does not have human-rendering."""

    metadata = {"render_modes": ["rgb_array_list"], "render_fps": 4}

    def __init__(self):
        pass


class NoHumanNoRGB(gym.Env):
    """Environment that has neither human- nor rgb-rendering"""

    metadata = {"render_modes": ["ascii"], "render_fps": 4}

    def __init__(self, render_mode=None):
        assert render_mode in self.metadata["render_modes"]
        self.render_mode = render_mode

```

## High-Level Overview

This file is located at `tests/envs/utils_envs.py` and contains 50 lines of code.

## Detailed Python Analysis

### Classes (5)

- **RegisterDuringMakeEnv**: Class definition
- **ArgumentEnv**: Class definition
- **NoHuman**: Class definition
- **NoHumanOldAPI**: Class definition
- **NoHumanNoRGB**: Class definition

### Functions (5)

- **__init__**(self)
- **__init__**(self, arg1, arg2, arg3)
- **__init__**(self, render_mode=None)
- **__init__**(self)
- **__init__**(self, render_mode=None)

### Imports (2)

- import gym
- import and register an env

### Module Docstring

Used in `test_registration.py` to check if `env.make` can import and register an env


## Related Files

### Files in same directory:

- [test_make.py](../tests/envs/test_make.py_docs.md)
- [test_mujoco.py](../tests/envs/test_mujoco.py_docs.md)
- [__init__.py](../tests/envs/__init__.py_docs.md)
- [test_spec.py](../tests/envs/test_spec.py_docs.md)
- [test_register.py](../tests/envs/test_register.py_docs.md)
- [test_env_implementation.py](../tests/envs/test_env_implementation.py_docs.md)
- [test_envs.py](../tests/envs/test_envs.py_docs.md)
- [test_compatibility.py](../tests/envs/test_compatibility.py_docs.md)
- [utils.py](../tests/envs/utils.py_docs.md)


## Tests and Usage

No test information available.

