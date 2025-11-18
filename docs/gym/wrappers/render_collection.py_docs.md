# Documentation: gym/wrappers/render_collection.py

## File Metadata

- **Path**: `gym/wrappers/render_collection.py`
- **Type**: .py
- **Size**: 1,804 characters, 53 lines
- **Word Count**: 178 words

## Original Source

```python
"""A wrapper that adds render collection mode to an environment."""
import gym


class RenderCollection(gym.Wrapper):
    """Save collection of render frames."""

    def __init__(self, env: gym.Env, pop_frames: bool = True, reset_clean: bool = True):
        """Initialize a :class:`RenderCollection` instance.

        Args:
            env: The environment that is being wrapped
            pop_frames (bool): If true, clear the collection frames after .render() is called.
            Default value is True.
            reset_clean (bool): If true, clear the collection frames when .reset() is called.
            Default value is True.
        """
        super().__init__(env)
        assert env.render_mode is not None
        assert not env.render_mode.endswith("_list")
        self.frame_list = []
        self.reset_clean = reset_clean
        self.pop_frames = pop_frames

    @property
    def render_mode(self):
        """Returns the collection render_mode name."""
        return f"{self.env.render_mode}_list"

    def step(self, *args, **kwargs):
        """Perform a step in the base environment and collect a frame."""
        output = self.env.step(*args, **kwargs)
        self.frame_list.append(self.env.render())
        return output

    def reset(self, *args, **kwargs):
        """Reset the base environment, eventually clear the frame_list, and collect a frame."""
        result = self.env.reset(*args, **kwargs)

        if self.reset_clean:
            self.frame_list = []
        self.frame_list.append(self.env.render())

        return result

    def render(self):
        """Returns the collection of frames and, if pop_frames = True, clears it."""
        frames = self.frame_list
        if self.pop_frames:
            self.frame_list = []

        return frames

```

## High-Level Overview

This file is located at `gym/wrappers/render_collection.py` and contains 53 lines of code.

## Detailed Python Analysis

### Classes (1)

- **RenderCollection**: Class definition

### Functions (5)

- **__init__**(self, env: gym.Env, pop_frames: bool = True, reset_clean: bool = True)
- **render_mode**(self)
- **step**(self, *args, **kwargs)
- **reset**(self, *args, **kwargs)
- **render**(self)

### Imports (1)

- import gym

### Module Docstring

A wrapper that adds render collection mode to an environment.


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

