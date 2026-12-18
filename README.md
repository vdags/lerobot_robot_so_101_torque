# SO-101 follower with motor current observations

This driver adds six motor current readings to the SO-101 follower's six joint
positions. The `.torque` fields contain `Present_Current` readings. They have
not been converted to joint torque in N·m. The robot still accepts six position
commands. It allows to record, train and run policies considering not only position but also torque.

## Integrate with LeRobot

These instructions match LeRobot commit `b532247e4`(lerobot v.0.7.2). Start in the LeRobot
checkout with its editable installation active. The commands assume this
repository is next to it at `../lerobot_robot_so_101_torque`.

It follows contribution standards from lerobot [docs](https://huggingface.co/docs/lerobot/main/en/integrate_hardware#using-your-own-lerobot-devices-).

Nevertheless, there's a need of modifying a couple of other files for compatibility with torque values. You can copy and paste modified files joined here in place of equivalent lerobot's repo files as done in quickstart or follow changes explained below. **This modified files are still completely compatible with other lerobot uses.**

### Quickstart: Add the driver to the robots package

For a fresh checkout, run the following from the LeRobot root. If the driver
directory already exists, compare the Python files before replacing anything.

```bash
mkdir src/lerobot/robots/so_follower_torque &&
    cp ../lerobot_robot_so_101_torque/so_follower_torque/*.py src/lerobot/robots/so_follower_torque/
```

The driver uses relative imports within `lerobot.robots`. Its configuration
already registers `so101_follower_torque` through
`@RobotConfig.register_subclass("so101_follower_torque")`.


### What is behind:
 
 #### 1. Add the robot to the factory

In `src/lerobot/robots/utils.py`, inside `make_robot_from_config()`, insert
this branch immediately after the standard `so101_follower` branch.

```python
    elif config.type == "so101_follower_torque":
        from .so_follower_torque import SOFollowerTorque

        return SOFollowerTorque(config)
```

#### 2. Register the driver in both command-line scripts

Edit both files below. Each command imports the driver independently so that
the configuration decorator runs before argument parsing.

- `src/lerobot/scripts/lerobot_record.py`
- `src/lerobot/scripts/lerobot_rollout.py`

In each existing `from lerobot.robots import (` block, add one line immediately
after `so_follower,`.

```diff
     so_follower,
+    so_follower_torque,
```

Use `--robot.type=so101_follower_torque` with both commands. The recording
script needs no further changes.

#### 3. Preserve current readings during local rollout

In `src/lerobot/rollout/context.py`, find `build_rollout_context()` and edit
only the filter that builds `observation_features_hw`.

```diff
-            if isinstance(v, tuple) or (v is float and (keep_all or k.endswith((".pos", ".vel"))))
+            if isinstance(v, tuple) or (v is float and (keep_all or k.endswith((".pos", ".vel", ".torque"))))
```

This change retains scalar `.torque` observations for **all** robots using
this filter. Leave the nearby `action_features_hw` filter unchanged.

Without this edit, local rollout drops all six current readings. A policy
trained on the full state then receives six values and fails when the
normalizer subtracts its 12-element mean.

## Verify without connecting hardware

Run both help commands from the same environment used for recording and rollout.
Each should list `so101_follower_torque` among the robot choices.

```bash
lerobot-record --help | grep -F so101_follower_torque
lerobot-rollout --help | grep -F so101_follower_torque
```

The help commands check registration only. Before using a policy, compare
the dataset's `meta/info.json` feature names with the checkpoint's
`config.json` input and output shapes.

| Feature | Shape | Order |
| --- | --- | --- |
| `observation.state` | `[12]` | All six `.pos` values, then all six `.torque` values |
| `action` | `[6]` | Six `.pos` values |

Both groups use the same joint order — `shoulder_pan`, `shoulder_lift`,
`elbow_flex`, `wrist_flex`, `wrist_roll`, `gripper`. Camera images are
separate inputs. A position-only checkpoint expects a different state layout.
