# G1 Gait Studio

<table align="center">
  <tr>
    <td align="center"><img src="docs/media/GETO_WALK_CROPPED.gif" width="140" alt="Geto walking"></td>
    <td align="center"><b>➜</b></td>
    <td align="center"><img src="docs/media/geto_walk_studio.gif" width="140" alt="Geto's walk designed in Gait Studio"></td>
    <td align="center"><b>➜</b></td>
    <td align="center"><img src="docs/media/geto_walk_sim.gif" width="140" alt="The trained policy walking at 0.4 m/s in simulation"></td>
    <td align="center"><b>➜</b></td>
    <td align="center"><img src="docs/media/geto_real.gif" width="140" alt="The policy on the real G1"></td>
  </tr>
  <tr>
    <td align="center"><sub>Reference animation</sub></td>
    <td></td>
    <td align="center"><sub>Gait Studio</sub></td>
    <td></td>
    <td align="center"><sub>Simulation</sub></td>
    <td></td>
    <td align="center"><sub>Deployment</sub></td>
  </tr>
</table>

Design the **style** of a walk for the Unitree G1 in your browser, train a policy that walks in
that style at any speed, then run it in a simulator and on the real robot.

```
 Design            Train              Export            Run
 gait-studio  ──►  gait-roa      ──►  gait-export  ──►  gait-robot  (simulator or real G1)
```

- [Install](#install)
- [Quick start](#quick-start)
- [1. Design a walk](#1-design-a-walk)
- [2. Train](#2-train)
- [3. Export](#3-export)
- [4. Run in the simulator](#4-run-in-the-simulator)
- [5. Run on the real G1](#5-run-on-the-real-g1)
- [Gallery](#gallery)
- [Controls](#controls)
- [Good to know](#good-to-know)

---

## Install

Linux, [uv](https://docs.astral.sh/uv/), and an NVIDIA GPU for training (designing and
simulating don't need one).

```bash
git clone <this repo> && cd <repo>
uv sync
uv run wandb login          # or add --agent.logger tensorboard when training
```

Run everything from the repo root unless noted.

---

## Quick start

```bash
# 1. Design: open http://localhost:8080, then File → Export for training
uv run gait-studio --gait gaits/penguin_waddle.yaml

# 2. Train (~4 h on one RTX 4090)
uv run gait-roa --reference exports/my_walk.npz

# 3. Export and check
uv run gait-export --reference exports/my_walk.npz \
    --checkpoint logs/rsl_rl/gait_style_my_walk/<date>_roa_finetune/model_3999.pt
uv run gait-deploy-check deploy/my_walk

# 4. Simulate (two terminals)
uv run gait-robot-sim deploy/my_walk                 # viewer at http://localhost:8090
uv run gait-robot deploy/my_walk --robot sim         # type keys here
```

Then in terminal 2: `i` → lower **Elastic Band → Length** until the feet touch → `m` →
untick **Elastic Band → Enabled** → `e` to set a speed → hold `w`. `o` stops.

---

## 1. Design a walk

![Gait Studio](docs/media/studio.png)

```bash
uv run gait-studio [--gait gaits/default.yaml] [--port 8080]
```

You design **one step** (the left); the right step mirrors it.

1. **Start from** a walk in `gaits/` (default, march, sneak, swagger, penguin_waddle,
   zombie_shamble, …).
2. **Shape it** with the Style sliders: height, lean, knee lift, heel kick, arm swing, elbows,
   bounce, sway, step length and step time. Top speed = step length ÷ step time.
3. **Fine-tune** (optional): click a body part and turn its joint rings.
4. **Check it**: **Watch at** plays slower speeds; red marks on the phase bar mean joint
   limits or jerky motion.
5. **Export**: **File → ⬇ Export for training…** writes `exports/<walk>.npz`.
   **Save as…** keeps the editable `.yaml`.

Slower speeds, standing still, turning and walking backwards are all generated from that one
step.

---

## 2. Train

```bash
uv run gait-roa --reference exports/<walk>.npz
```

This runs three stages back to back (teacher → distill → fine-tune, ~4 h total on an RTX
4090). The checkpoint you want is the last one of the fine-tune run:
`logs/rsl_rl/gait_style_<walk>/<date>_roa_finetune/model_3999.pt`.

Useful options: `--env.scene.num-envs 4096` (less GPU memory, slower), `--gpu-ids 1`,
`--teacher PATH` / `--student PATH` to reuse a finished stage.

**Check before exporting:**

```bash
GAIT_ROA_STAGE=student uv run gait-eval --reference exports/<walk>.npz --checkpoint <model.pt>
GAIT_ROA_STAGE=student uv run gait-play --reference exports/<walk>.npz --viewer viser --checkpoint-file <model.pt>
```

---

## 3. Export

```bash
uv run gait-export --reference exports/<walk>.npz --checkpoint <model.pt>   # → deploy/<walk>/
uv run gait-deploy-check deploy/<walk>
```

**Always run `gait-deploy-check` after exporting.** It fails if the robot-side program
doesn't reproduce training exactly. Every folder in `deploy/` is a policy you can switch to
from the viewers.

---

## 4. Run in the simulator

```bash
uv run gait-robot-sim deploy/<walk>                # terminal 1: viewer at http://localhost:8090
uv run gait-robot deploy/<walk> --robot sim        # terminal 2: type keys here
```

The robot starts hanging on a gantry, like the real one. Follow the
[session order](#session-order); use **Elastic Band** in the viewer to lower and release it,
and **Reset** to hang it back up. **Show reference gait** overlays the designed walk.

---

## 5. Run on the real G1

Robot I/O goes through `unitree_interface`, a C++ binding for the G1 from [far-unitree-sdk](https://github.com/amazon-far/unitree_sdk2) (Amazon FAR's fork of `unitree_sdk2`, on PyPI). The pure-Python SDK can't keep up with `rt/lowstate` on the Jetson. `uv sync --extra g1` installs it.

Requirements: robot hanging on the gantry, **mode_machine 5**, stock rubber hands. 

**One-time setup:**

```bash
# on your PC
rsync -a deploy/<walk> <user>@<jetson>:<repo>/deploy/

# on the Jetson
cd <repo>/robot
uv sync --extra g1
```

The binding only installs on the Jetson (aarch64, Python 3.10); elsewhere `gait-robot --robot g1`
refuses to start. Don't `pip install unitree-interface`; the PyPI package of that name is a
different one.

**Run, on the Jetson:**

```bash
cd <repo>/robot
uv run --extra g1 gait-robot ../deploy/<walk> --robot g1
```

The motors start limp. From a wired PC instead of the Jetson, add `--interface <name>`.

The policy viewer is at `http://<robot-ip>:8091` (or tunnel with
`ssh -L 8091:localhost:8091 -L 8092:localhost:8092 <user>@<jetson-ip>`). Check that the drawn
robot matches the real one and the gravity arrow points straight down before pressing `m`.

---

## Gallery

<table align="center">
  <tr>
    <td align="center" valign="top" width="25%">
      <img src="docs/media/real_backwards.gif" width="160" alt="Walking backwards on the real G1"><br>
      <b>Walking backwards</b>
    </td>
    <td align="center" valign="top" width="25%">
      <img src="docs/media/real_turning.gif" width="160" alt="Turning on the real G1"><br>
      <b>Turning</b>
    </td>
    <td align="center" valign="top" width="25%">
      <img src="docs/media/real_walk_3.gif" width="160" alt="Penguin waddle on the real G1"><br>
      <b>Penguin waddle</b>
    </td>
    <td align="center" valign="top" width="25%">
      <img src="docs/media/real_walk_4.gif" width="160" alt="Bouncy walking on the real G1"><br>
      <b>Bouncy walking</b>
    </td>
  </tr>
  <tr>
    <td align="center" valign="top" width="25%">
      <img src="docs/media/real_walk_5.gif" width="160" alt="Zombie shamble on the real G1"><br>
      <b>Zombie shamble</b>
    </td>
    <td align="center" valign="top" width="25%">
      <img src="docs/media/real_walk_6.gif" width="160" alt="Sumo squat on the real G1"><br>
      <b>Sumo squat</b>
    </td>
    <td align="center" valign="top" width="25%">
      <img src="docs/media/real_walk_7.gif" width="160" alt="Dance walking on the real G1"><br>
      <b>Dance walking</b>
    </td>
    <td></td>
  </tr>
</table>

---

## Controls

Same keys in the simulator and on the robot, typed in the `gait-robot` terminal.

| Key | Remote | Does |
|---|---|---|
| `i` | A | stand: move to the standing pose and hold |
| `m` | R1 | hand over to the policy |
| `o` | R2 | **stop**: motors go limp (overrides everything) |
| `w` / `s` (hold) | left stick | walk forward / backwards |
| `e` / `q` | | speed up / down by 0.05 m/s |
| `a` / `d` (hold) | right stick | turn left / right |
| space | B | speed to 0 |

### Session order

1. `i` while the robot hangs.
2. Lower it until the feet carry its weight.
3. Check the policy viewer: robot matches, gravity arrow straight down, checks green.
4. `m`, wait for "Ramp done".
5. Release the gantry.
6. `e` to set a speed, hold `w`.

**Stopping:** `o` is the stop. Don't use `i` on the floor; the robot can't balance in the
standing pose and falls. The program also goes limp on its own if a joint flails, the loop
stalls or the robot's state stops arriving.

**Tip:** a terminal stops repeating a held key when you press another. Tick *Keyboard teleop
in the browser* in either viewer and use the keys there instead.

### Go to distance

In either viewer's **Go to distance** folder, enter a distance (negative = backwards) and a
top speed, then **Execute**. It holds a straight line and brakes near the goal. Any key
takes over. It measures with leg odometry by default, or a ROS 2 `nav_msgs/Odometry` DDS
topic (`--odom-topic`, default `/g1/odom`).

---

## Good to know

- Forward, backwards and turning only; no sideways walking. Top speed is the designed speed.
- The design isn't checked for balance; extreme styles may come out toned down.
- Below ~60 cm pelvis height the ankles hit their limits (the studio warns).
- Re-export the `.npz` after changing the walk-generation code.
- Running a second simulator: set the same `GAIT_LINK_PORT=<base>` before both commands and
  give each one different viewer ports.
- Tests: `uv run pytest` (root) and `cd robot && uv run pytest` (no robot needed).

---

## License

Copyright 2026 JasonLiang12321. Licensed under the [Apache License 2.0](LICENSE).
