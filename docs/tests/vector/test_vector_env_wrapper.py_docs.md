# Documentation: tests/vector/test_vector_env_wrapper.py

## File Metadata

- **Path**: `tests/vector/test_vector_env_wrapper.py`
- **Type**: .py
- **Size**: 972 characters, 32 lines
- **Word Count**: 82 words

## Original Source

```python
import numpy as np

from gym.vector import VectorEnvWrapper, make


class DummyWrapper(VectorEnvWrapper):
    def __init__(self, env):
        self.env = env
        self.counter = 0

    def reset_async(self, **kwargs):
        super().reset_async()
        self.counter += 1


def test_vector_env_wrapper_inheritance():
    env = make("FrozenLake-v1", asynchronous=False)
    wrapped = DummyWrapper(env)
    wrapped.reset()
    assert wrapped.counter == 1


def test_vector_env_wrapper_attributes():
    """Test if `set_attr`, `call` methods for VecEnvWrapper get correctly forwarded to the vector env it is wrapping."""
    env = make("CartPole-v1", num_envs=3)
    wrapped = DummyWrapper(make("CartPole-v1", num_envs=3))

    assert np.allclose(wrapped.call("gravity"), env.call("gravity"))
    env.set_attr("gravity", [20.0, 20.0, 20.0])
    wrapped.set_attr("gravity", [20.0, 20.0, 20.0])
    assert np.allclose(wrapped.get_attr("gravity"), env.get_attr("gravity"))

```

## High-Level Overview

This file is located at `tests/vector/test_vector_env_wrapper.py` and contains 32 lines of code.

## Detailed Python Analysis

### Classes (1)

- **DummyWrapper**: Class definition

### Functions (4)

- **__init__**(self, env)
- **reset_async**(self, **kwargs)
- **test_vector_env_wrapper_inheritance**()
- **test_vector_env_wrapper_attributes**()

### Imports (2)

- import numpy as np
- from `gym.vector` import VectorEnvWrapper, make

### Module Docstring

Test if `set_attr`, `call` methods for VecEnvWrapper get correctly forwarded to the vector env it is wrapping.


## Related Files

### Files in same directory:

- [test_vector_env_info.py](../tests/vector/test_vector_env_info.py_docs.md)
- [__init__.py](../tests/vector/__init__.py_docs.md)
- [test_vector_make.py](../tests/vector/test_vector_make.py_docs.md)
- [test_async_vector_env.py](../tests/vector/test_async_vector_env.py_docs.md)
- [test_vector_env.py](../tests/vector/test_vector_env.py_docs.md)
- [test_numpy_utils.py](../tests/vector/test_numpy_utils.py_docs.md)
- [test_sync_vector_env.py](../tests/vector/test_sync_vector_env.py_docs.md)
- [utils.py](../tests/vector/utils.py_docs.md)
- [test_shared_memory.py](../tests/vector/test_shared_memory.py_docs.md)


## Tests and Usage

This appears to be a test file.

**Run with**: `pytest tests/vector/test_vector_env_wrapper.py`

