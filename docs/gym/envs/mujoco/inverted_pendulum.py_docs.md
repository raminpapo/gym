# Documentation: gym/envs/mujoco/inverted_pendulum.py

## File Metadata

- **Path**: `gym/envs/mujoco/inverted_pendulum.py`
- **Type**: .py
- **Size**: 1,596 characters, 57 lines
- **Word Count**: 121 words

## Original Source

```python
import numpy as np

from gym import utils
from gym.envs.mujoco import MuJocoPyEnv
from gym.spaces import Box


class InvertedPendulumEnv(MuJocoPyEnv, utils.EzPickle):
    metadata = {
        "render_modes": [
            "human",
            "rgb_array",
            "depth_array",
        ],
        "render_fps": 25,
    }

    def __init__(self, **kwargs):
        utils.EzPickle.__init__(self, **kwargs)
        observation_space = Box(low=-np.inf, high=np.inf, shape=(4,), dtype=np.float64)
        MuJocoPyEnv.__init__(
            self,
            "inverted_pendulum.xml",
            2,
            observation_space=observation_space,
            **kwargs
        )

    def step(self, a):
        reward = 1.0
        self.do_simulation(a, self.frame_skip)

        ob = self._get_obs()
        terminated = bool(not np.isfinite(ob).all() or (np.abs(ob[1]) > 0.2))

        if self.render_mode == "human":
            self.render()
        return ob, reward, terminated, False, {}

    def reset_model(self):
        qpos = self.init_qpos + self.np_random.uniform(
            size=self.model.nq, low=-0.01, high=0.01
        )
        qvel = self.init_qvel + self.np_random.uniform(
            size=self.model.nv, low=-0.01, high=0.01
        )
        self.set_state(qpos, qvel)
        return self._get_obs()

    def _get_obs(self):
        return np.concatenate([self.sim.data.qpos, self.sim.data.qvel]).ravel()

    def viewer_setup(self):
        assert self.viewer is not None
        self.viewer.cam.trackbodyid = 0
        self.viewer.cam.distance = self.model.stat.extent

```

## High-Level Overview

This file is located at `gym/envs/mujoco/inverted_pendulum.py` and contains 57 lines of code.

## Detailed Python Analysis

### Classes (1)

- **InvertedPendulumEnv**: Class definition

### Functions (5)

- **__init__**(self, **kwargs)
- **step**(self, a)
- **reset_model**(self)
- **_get_obs**(self)
- **viewer_setup**(self)

### Imports (4)

- import numpy as np
- from `gym` import utils
- from `gym.envs.mujoco` import MuJocoPyEnv
- from `gym.spaces` import Box


## Related Files

### Files in same directory:

- [half_cheetah.py](../gym/envs/mujoco/half_cheetah.py_docs.md)
- [humanoid.py](../gym/envs/mujoco/humanoid.py_docs.md)
- [__init__.py](../gym/envs/mujoco/__init__.py_docs.md)
- [hopper_v3.py](../gym/envs/mujoco/hopper_v3.py_docs.md)
- [pusher_v4.py](../gym/envs/mujoco/pusher_v4.py_docs.md)
- [swimmer.py](../gym/envs/mujoco/swimmer.py_docs.md)
- [walker2d_v4.py](../gym/envs/mujoco/walker2d_v4.py_docs.md)
- [humanoid_v4.py](../gym/envs/mujoco/humanoid_v4.py_docs.md)
- [reacher.py](../gym/envs/mujoco/reacher.py_docs.md)
- [walker2d.py](../gym/envs/mujoco/walker2d.py_docs.md)


## Tests and Usage

No test information available.

