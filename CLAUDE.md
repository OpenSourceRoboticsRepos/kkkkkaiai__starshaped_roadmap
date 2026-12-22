# CLAUDE.md

Guidance for Claude Code (claude.ai/code) in this repository.

## What it is

Code of "Robot Navigation in Unknown and Cluttered Workspace with Dynamical System Modulation in Starshaped Roadmap" (ICRA 2025, arXiv 2403.11484). A TurtleBot3 Waffle with a 2D lidar navigates an unknown world in Gazebo (ROS 1 Noetic): each scan is fitted as a starshaped region, frontier points between obstacle clusters become roadmap nodes, and a reactive controller steers to the next node.

## Layout

- `env/`: catkin package `starworlds`: worlds (`rectangle_world` = Forest, `world1` = Maze of the paper), robot URDF, launch file with rviz.
- `ss_rm/star_ros.py`: the navigation node (plain script, run from `ss_rm/`). Start and goal are constants; the regions used in the paper are in the comments below them.
- `ss_rm/starshaped_re/`: the paper's method. `starshaped_fit.py` (piecewise cubic boundary, DBSCAN frontiers), `graph.py` (roadmap and search), `modulation.py` (modulation matrix).
- `ss_rm/{vartools,dynamic_obstacle_avoidance,fast_obstacle_avoidance}/`: vendored libraries by L. Huber.

## Which controller runs

The main loop calls `SampledAvoider.avoid` (FOA), i.e. the "FOA with RM" baseline of Table I. The modulation controller is `modulation_nearest_group` in the same file, which the main loop never calls.

## Build and run

Upstream: `catkin_make`, `roslaunch starworlds turtlebot_simulation.launch`, then `python star_ros.py` in `ss_rm/`. `requirements.txt` lacks scikit-learn and networkx.

## Docker

- `Dockerfile`: Noetic, Gazebo 11, pinned Python packages; usage in its header.
- `docker/headless.launch`: the upstream launch without rviz and camera filter.
- `docker/star_ros_eval.patch`: applied to a copy (`star_ros_eval.py`): start, goal and controller from `SR_START`, `SR_GOAL`, `SR_CONTROLLER` (`ours`, `ours_pulsive`, `foa_rm`, `foa`), time limits, JSON result.
- `docker/evaluate.py`: random trials, success rate, travel time ratio and path length ratio as in Table I.

No GPU is needed (the lidar is a CPU ray sensor; the depth camera is disabled without a display).
