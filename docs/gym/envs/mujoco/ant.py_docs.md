# Documentation: gym/envs/mujoco/ant.py

## File Metadata

- **Path**: `gym/envs/mujoco/ant.py`
- **Type**: .py
- **Size**: 2,400 characters, 81 lines
- **Word Count**: 184 words

## Original Source

```python
import numpy as np

from gym import utils
from gym.envs.mujoco import MuJocoPyEnv
from gym.spaces import Box


class AntEnv(MuJocoPyEnv, utils.EzPickle):
    metadata = {
        "render_modes": [
            "human",
            "rgb_array",
            "depth_array",
        ],
        "render_fps": 20,
    }

    def __init__(self, **kwargs):
        observation_space = Box(
            low=-np.inf, high=np.inf, shape=(111,), dtype=np.float64
        )
        MuJocoPyEnv.__init__(
            self, "ant.xml", 5, observation_space=observation_space, **kwargs
        )
        utils.EzPickle.__init__(self, **kwargs)

    def step(self, a):
        xposbefore = self.get_body_com("torso")[0]
        self.do_simulation(a, self.frame_skip)
        xposafter = self.get_body_com("torso")[0]

        forward_reward = (xposafter - xposbefore) / self.dt
        ctrl_cost = 0.5 * np.square(a).sum()
        contact_cost = (
            0.5 * 1e-3 * np.sum(np.square(np.clip(self.sim.data.cfrc_ext, -1, 1)))
        )
        survive_reward = 1.0
        reward = forward_reward - ctrl_cost - contact_cost + survive_reward
        state = self.state_vector()
        not_terminated = (
            np.isfinite(state).all() and state[2] >= 0.2 and state[2] <= 1.0
        )
        terminated = not not_terminated
        ob = self._get_obs()

        if self.render_mode == "human":
            self.render()
        return (
            ob,
            reward,
            terminated,
            False,
            dict(
                reward_forward=forward_reward,
                reward_ctrl=-ctrl_cost,
                reward_contact=-contact_cost,
                reward_survive=survive_reward,
            ),
        )

    def _get_obs(self):
        return np.concatenate(
            [
                self.sim.data.qpos.flat[2:],
                self.sim.data.qvel.flat,
                np.clip(self.sim.data.cfrc_ext, -1, 1).flat,
            ]
        )

    def reset_model(self):
        qpos = self.init_qpos + self.np_random.uniform(
            size=self.model.nq, low=-0.1, high=0.1
        )
        qvel = self.init_qvel + self.np_random.standard_normal(self.model.nv) * 0.1
        self.set_state(qpos, qvel)
        return self._get_obs()

    def viewer_setup(self):
        assert self.viewer is not None
        self.viewer.cam.distance = self.model.stat.extent * 0.5

```

## High-Level Overview

This file is located at `gym/envs/mujoco/ant.py` and contains 81 lines of code.

## Detailed Python Analysis

### Classes (1)

- **AntEnv**: Class definition

### Functions (5)

- **__init__**(self, **kwargs)
- **step**(self, a)
- **_get_obs**(self)
- **reset_model**(self)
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

