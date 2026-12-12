# TIAGo Robot Laundry Simulation

This project runs the TIAGo robot in Gazebo for a laundry/object-detection task. The supported setup uses Docker, ROS Noetic, and NVIDIA/host-compatible Linux graphics.

## Requirements

- Ubuntu/Linux computer
- Docker and Docker Compose v2
- X11 desktop environment
- Internet connection for the first Docker build

## 1. Install Docker

```bash
sudo apt-get update
sudo apt-get install -y docker.io docker-compose-v2 x11-xserver-utils

sudo systemctl enable --now docker
sudo usermod -aG docker "$USER"
```

Log out and log back in, or run:

```bash
newgrp docker
```

Verify Docker:

```bash
docker ps
```

## 2. Download the repository

```bash
git clone https://github.com/ceazarr/Tiago_Robot.git
cd Tiago_Robot
```

## 3. Prepare the optional dataset/model directory

The vision package expects a YOLO ONNX model at:

```text
/dataset/runs/segment/train/weights/best.onnx
```

The repository currently maps `/home/par1adux/dataset` on the host to `/dataset` in the Docker container. If that directory is not yours, edit `docker/docker-compose.yml` and change:

```yaml
- /home/par1adux/dataset:/dataset
```

For example, to use a directory in your home folder:

```yaml
- ~/dataset:/dataset
```

Then put your model at:

```text
~/dataset/runs/segment/train/weights/best.onnx
```

The Docker compose path must point to a real host directory. Create it if needed:

```bash
mkdir -p ~/dataset
```

Vision is optional for starting Gazebo; a model is required only when running the vision launch command below.

## 4. Start the simulation

Allow the container to use the Linux desktop:

```bash
cd docker
chmod +x run_sim.sh
xhost +local:root
./run_sim.sh
```

This builds the workspace if needed, starts Gazebo, launches the TIAGo robot, and opens RViz.

To stop the simulation, press `Ctrl+C` in the terminal running the script.

## Run commands individually

### Build only

```bash
cd docker
./run_sim.sh --build-only
```

### Start Gazebo/RViz only

```bash
cd docker
./run_sim.sh --run-only
```

### Open an interactive container shell

```bash
cd docker
./run_sim.sh --interactive
```

Inside the container, source the ROS environments and start the same simulation manually:

```bash
source /tiago_public_ws/devel/setup.bash
source devel/setup.bash

roslaunch object_detection_world tiago.launch \
  world_suffix:=laundry_room \
  robot_pos:="-x 0.80 -y 0.0 -z 0.0 -Y 1.57"
```

## Optional ROS modules

Open another container shell:

```bash
cd docker
./run_sim.sh --interactive
```

Source the environments in every new shell:

```bash
source /tiago_public_ws/devel/setup.bash
source devel/setup.bash
```

### Start vision

Requires the ONNX model at `/dataset/runs/segment/train/weights/best.onnx`:

```bash
roslaunch tiago_vision tiago_vision.launch
```

### Start navigation

```bash
roslaunch laundry_navigation laundry_navigation.launch
```

Move to a named pose:

```bash
rosservice call /laundry_navigation/go_to_named_pose "name: 'source_observation'"
```

### Start automatic target navigation

```bash
roslaunch laundry_navigation target_front_autonav.launch \
  target_topic:=/tiago_vision/clothes_drop_target \
  navigate_once:=true
```

### Start manipulation

```bash
roslaunch tiago_control manipulation.launch
```

## Useful checks

Check connected ROS topics:

```bash
rostopic list
```

Check the robot pose:

```bash
rosrun tf tf_echo map base_footprint
```

Clear the navigation costmaps:

```bash
rosservice call /move_base/clear_costmaps
```

Check the vision target:

```bash
rostopic echo -n 1 /tiago_vision/clothes_drop_target
```

See `docs/navigation_usage.md` for more navigation examples.

## Common problems

### Docker permission denied

Make sure Docker was added to your user and log out/back in:

```bash
sudo usermod -aG docker "$USER"
newgrp docker
```

### Gazebo or RViz does not appear

Install X11 support and grant local container access:

```bash
sudo apt-get install -y x11-xserver-utils
xhost +local:root
```

### Vision reports that the model is missing

Confirm the host dataset directory and model path:

```bash
ls ~/dataset/runs/segment/train/weights/best.onnx
```

Update the `/dataset` volume mapping in `docker/docker-compose.yml` if needed.
