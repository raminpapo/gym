# Documentation: gym/wrappers/flatten_observation.py

## File Metadata

- **Path**: `gym/wrappers/flatten_observation.py`
- **Type**: .py
- **Size**: 1,092 characters, 41 lines
- **Word Count**: 92 words

## Original Source

```python
"""Wrapper for flattening observations of an environment."""
import gym
import gym.spaces as spaces


class FlattenObservation(gym.ObservationWrapper):
    """Observation wrapper that flattens the observation.

    Example:
        >>> import gym
        >>> env = gym.make('CarRacing-v1')
        >>> env.observation_space.shape
        (96, 96, 3)
        >>> env = FlattenObservation(env)
        >>> env.observation_space.shape
        (27648,)
        >>> obs = env.reset()
        >>> obs.shape
        (27648,)
    """

    def __init__(self, env: gym.Env):
        """Flattens the observations of an environment.

        Args:
            env: The environment to apply the wrapper
        """
        super().__init__(env)
        self.observation_space = spaces.flatten_space(env.observation_space)

    def observation(self, observation):
        """Flattens an observation.

        Args:
            observation: The observation to flatten

        Returns:
            The flattened observation
        """
        return spaces.flatten(self.env.observation_space, observation)

```

## High-Level Overview

This file is located at `gym/wrappers/flatten_observation.py` and contains 41 lines of code.

## Detailed Python Analysis

### Classes (1)

- **FlattenObservation**: Class definition

### Functions (2)

- **__init__**(self, env: gym.Env)
- **observation**(self, observation)

### Imports (3)

- import gym
- import gym.spaces as spaces
- import gym

### Module Docstring

Wrapper for flattening observations of an environment.


## Related Files

### Files in same directory:

- [transform_observation.py](../gym/wrappers/transform_observation.py_docs.md)
- [order_enforcing.py](../gym/wrappers/order_enforcing.py_docs.md)
- [__init__.py](../gym/wrappers/__init__.py_docs.md)
- [env_checker.py](../gym/wrappers/env_checker.py_docs.md)
- [clip_action.py](../gym/wrappers/clip_action.py_docs.md)
- [time_limit.py](../gym/wrappers/time_limit.py_docs.md)
- [resize_observation.py](../gym/wrappers/resize_observation.py_docs.md)
- [human_rendering.py](../gym/wrappers/human_rendering.py_docs.md)
- [autoreset.py](../gym/wrappers/autoreset.py_docs.md)
- [compatibility.py](../gym/wrappers/compatibility.py_docs.md)


## Tests and Usage

No test information available.

