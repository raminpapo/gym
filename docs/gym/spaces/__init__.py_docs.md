# Documentation: gym/spaces/__init__.py

## File Metadata

- **Path**: `gym/spaces/__init__.py`
- **Type**: .py
- **Size**: 1,266 characters, 40 lines
- **Word Count**: 137 words

## Original Source

```python
"""This module implements various spaces.

Spaces describe mathematical sets and are used in Gym to specify valid actions and observations.
Every Gym environment must have the attributes ``action_space`` and ``observation_space``.
If, for instance, three possible actions (0,1,2) can be performed in your environment and observations
are vectors in the two-dimensional unit cube, the environment code may contain the following two lines::

    self.action_space = spaces.Discrete(3)
    self.observation_space = spaces.Box(0, 1, shape=(2,))
"""
from gym.spaces.box import Box
from gym.spaces.dict import Dict
from gym.spaces.discrete import Discrete
from gym.spaces.graph import Graph, GraphInstance
from gym.spaces.multi_binary import MultiBinary
from gym.spaces.multi_discrete import MultiDiscrete
from gym.spaces.sequence import Sequence
from gym.spaces.space import Space
from gym.spaces.text import Text
from gym.spaces.tuple import Tuple
from gym.spaces.utils import flatdim, flatten, flatten_space, unflatten

__all__ = [
    "Space",
    "Box",
    "Discrete",
    "Text",
    "Graph",
    "GraphInstance",
    "MultiDiscrete",
    "MultiBinary",
    "Tuple",
    "Sequence",
    "Dict",
    "flatdim",
    "flatten_space",
    "flatten",
    "unflatten",
]

```

## High-Level Overview

This file is located at `gym/spaces/__init__.py` and contains 40 lines of code.

## Detailed Python Analysis

### Imports (11)

- from `gym.spaces.box` import Box
- from `gym.spaces.dict` import Dict
- from `gym.spaces.discrete` import Discrete
- from `gym.spaces.graph` import Graph, GraphInstance
- from `gym.spaces.multi_binary` import MultiBinary
- from `gym.spaces.multi_discrete` import MultiDiscrete
- from `gym.spaces.sequence` import Sequence
- from `gym.spaces.space` import Space
- from `gym.spaces.text` import Text
- from `gym.spaces.tuple` import Tuple
- from `gym.spaces.utils` import flatdim, flatten, flatten_space, unflatten

### Module Docstring

This module implements various spaces.

Spaces describe mathematical sets and are used in Gym to specify valid actions and observations.
Every Gym environment must have the attributes ``action_space`` and ``observation_space``.
If, for instance, three possible actions (0,1,2) can be performed in your environment and observations
are vectors in the two-dimensional unit cube, the environment code may contain the following two lines::

    self.action_space = spaces.Discrete(3)
    self.observation...


## Related Files

### Files in same directory:

- [dict.py](../gym/spaces/dict.py_docs.md)
- [tuple.py](../gym/spaces/tuple.py_docs.md)
- [space.py](../gym/spaces/space.py_docs.md)
- [text.py](../gym/spaces/text.py_docs.md)
- [box.py](../gym/spaces/box.py_docs.md)
- [multi_binary.py](../gym/spaces/multi_binary.py_docs.md)
- [sequence.py](../gym/spaces/sequence.py_docs.md)
- [graph.py](../gym/spaces/graph.py_docs.md)
- [multi_discrete.py](../gym/spaces/multi_discrete.py_docs.md)


## Tests and Usage

No test information available.

