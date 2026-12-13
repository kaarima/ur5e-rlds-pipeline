# ur5e rlds pipeline

drive a simulated UR5e with the keyboard, record demos, export them to RLDS so VLA models can learn from them.
keyboard: the original robot interface.

```
simulated UR5e (URSim) → keyboard teleop (LeRobot) → recorded episodes → RLDS dataset
```

## status

works end to end: control the sim robot, drive it with the keyboard, record, two fake cameras (rendered live
from the robot's real pose with PyBullet), and convert LeRobot → RLDS with checks.
the full data schema is in `RLDS_Target_Schema.pdf`.

## you need

- Docker
- Python 3.10 and `venv`
- ROS Humble (`ros-humble-ur-description`, `ros-humble-xacro`), only to build the UR5e 3D model for the fake cameras
- an **X11** session. Wayland blocks the keyboard capture. check with `echo $XDG_SESSION_TYPE`

## setup

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### the other repos it needs

it runs on top of LeRobot and a UR5e keyboard teleop package, plus my changes:

```bash
# LeRobot, with CPU-only PyTorch (enough for recording)
git clone https://github.com/huggingface/lerobot.git third_party/lerobot
cd third_party/lerobot
git checkout <pinned-commit-from-keyteleop-readme>  # the lerobot_ur5e_keyteleop README says which commit
pip install --index-url https://download.pytorch.org/whl/cpu torch torchvision
pip install -e .
cd ../..

# the UR5e keyboard teleop package
git clone https://github.com/scy-v/lerobot_ur5e_keyteleop.git third_party/lerobot_ur5e_keyteleop
cd third_party/lerobot_ur5e_keyteleop
pip install -e ./lerobot_robot_ur5e
pip install -e ./lerobot_teleoperator_ur5e
cd ../..

# put my modified files in place
cp custom_code/run_record_MODIFIED.py third_party/lerobot_ur5e_keyteleop/scripts/core/run_record.py
cp custom_code/cfg.yaml third_party/lerobot_ur5e_keyteleop/scripts/config/cfg.yaml
cp custom_code/pybullet_render_camera.py third_party/lerobot_ur5e_keyteleop/lerobot_robot_ur5e/cameras/pybullet_render_camera.py

# symlink hack: lerobot_robot_ur5e and lerobot's own robot packages fight over a Python name.
# this makes them stop. don't ask, it works.
ln -s third_party/lerobot_ur5e_keyteleop/scripts third_party/_scripts_pathfix
```

### start the sim robot

open all the ports, not just the VNC one:

```bash
docker run --rm -it \
  -p 5900:5900 -p 6080:6080 -p 29999:29999 \
  -p 30001-30003:30001-30003 -p 30004:30004 -p 30020:30020 \
  -p 50001-50003:50001-50003 \
  --name ursim universalrobots/ursim_e-series
```

then in PolyScope (`http://localhost:6080/vnc.html?host=localhost&port=6080`): power the robot on and switch
**Local → Remote** (top right). forget this and nothing moves. ask me how i know.

check the connection:
```bash
python src/rtde_test.py
```

## record demos

```bash
PYTHONPATH=third_party/_scripts_pathfix \
PATH="venv/bin:$PATH" \
venv/bin/ur5e-record
```

keys: `w/s` = x, `a/d` = y, `q/e` = z, `r/t g/f b/v` = rotation, `→` = end episode, `←` = redo episode,
**`Esc` = save and quit. never Ctrl+C, it can throw away the whole session.** yes, the whole thing.

## convert to RLDS

```bash
python rlds_conversion/convert_to_rlds.py <lerobot_dataset_path> <output_name>
python rlds_conversion/validate_rlds.py
```

## where stuff is

```
src/                    RTDE connection test
custom_code/            my camera plugin + config changes
  pybullet_render_camera.py   camera that renders the robot's live pose
  run_record_MODIFIED.py      recording script with OpenCV + PyBullet cameras added
  cfg.yaml                    recording config
rlds_conversion/        LeRobot → RLDS + checks
RLDS_Target_Schema.pdf  the data schema
```

## not perfect

- the cameras are fake (rendered from the robot's joint state with PyBullet), not real cameras on a robot. the PDF explains why. a real webcam version (OpenCV) also works and can be switched back on.
- `reward` is always `0.0`. it's imitation learning, nobody's handing out points.
