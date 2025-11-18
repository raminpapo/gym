# Documentation: gym/wrappers/__init__.py

## File Metadata

- **Path**: `gym/wrappers/__init__.py`
- **Type**: .py
- **Size**: 1,356 characters, 24 lines
- **Word Count**: 95 words

## Original Source

```python
"""Module of wrapper classes."""
from gym import error
from gym.wrappers.atari_preprocessing import AtariPreprocessing
from gym.wrappers.autoreset import AutoResetWrapper
from gym.wrappers.clip_action import ClipAction
from gym.wrappers.filter_observation import FilterObservation
from gym.wrappers.flatten_observation import FlattenObservation
from gym.wrappers.frame_stack import FrameStack, LazyFrames
from gym.wrappers.gray_scale_observation import GrayScaleObservation
from gym.wrappers.human_rendering import HumanRendering
from gym.wrappers.normalize import NormalizeObservation, NormalizeReward
from gym.wrappers.order_enforcing import OrderEnforcing
from gym.wrappers.record_episode_statistics import RecordEpisodeStatistics
from gym.wrappers.record_video import RecordVideo, capped_cubic_video_schedule
from gym.wrappers.render_collection import RenderCollection
from gym.wrappers.rescale_action import RescaleAction
from gym.wrappers.resize_observation import ResizeObservation
from gym.wrappers.step_api_compatibility import StepAPICompatibility
from gym.wrappers.time_aware_observation import TimeAwareObservation
from gym.wrappers.time_limit import TimeLimit
from gym.wrappers.transform_observation import TransformObservation
from gym.wrappers.transform_reward import TransformReward
from gym.wrappers.vector_list_info import VectorListInfo

```

## High-Level Overview

This file is located at `gym/wrappers/__init__.py` and contains 24 lines of code.

## Detailed Python Analysis

### Imports (22)

- from `gym` import error
- from `gym.wrappers.atari_preprocessing` import AtariPreprocessing
- from `gym.wrappers.autoreset` import AutoResetWrapper
- from `gym.wrappers.clip_action` import ClipAction
- from `gym.wrappers.filter_observation` import FilterObservation
- from `gym.wrappers.flatten_observation` import FlattenObservation
- from `gym.wrappers.frame_stack` import FrameStack, LazyFrames
- from `gym.wrappers.gray_scale_observation` import GrayScaleObservation
- from `gym.wrappers.human_rendering` import HumanRendering
- from `gym.wrappers.normalize` import NormalizeObservation, NormalizeReward
- from `gym.wrappers.order_enforcing` import OrderEnforcing
- from `gym.wrappers.record_episode_statistics` import RecordEpisodeStatistics
- from `gym.wrappers.record_video` import RecordVideo, capped_cubic_video_schedule
- from `gym.wrappers.render_collection` import RenderCollection
- from `gym.wrappers.rescale_action` import RescaleAction
- from `gym.wrappers.resize_observation` import ResizeObservation
- from `gym.wrappers.step_api_compatibility` import StepAPICompatibility
- from `gym.wrappers.time_aware_observation` import TimeAwareObservation
- from `gym.wrappers.time_limit` import TimeLimit
- from `gym.wrappers.transform_observation` import TransformObservation

... and 2 more imports

### Module Docstring

Module of wrapper classes.


## Related Files

### Files in same directory:

- [transform_observation.py](../gym/wrappers/transform_observation.py_docs.md)
- [order_enforcing.py](../gym/wrappers/order_enforcing.py_docs.md)
- [env_checker.py](../gym/wrappers/env_checker.py_docs.md)
- [clip_action.py](../gym/wrappers/clip_action.py_docs.md)
- [time_limit.py](../gym/wrappers/time_limit.py_docs.md)
- [resize_observation.py](../gym/wrappers/resize_observation.py_docs.md)
- [human_rendering.py](../gym/wrappers/human_rendering.py_docs.md)
- [autoreset.py](../gym/wrappers/autoreset.py_docs.md)
- [compatibility.py](../gym/wrappers/compatibility.py_docs.md)


## Tests and Usage

No test information available.

