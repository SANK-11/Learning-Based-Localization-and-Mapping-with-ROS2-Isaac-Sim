# Learning-Based Localization and Mapping with ROS2 & Isaac Sim

## Ackermann Robot Autonomous Navigation using SLAM & Nav2 (ROS2)

This project demonstrates full autonomous navigation of an Ackermann steering robot inside a simulated maze environment using ROS2.

The robot first builds its own map using SLAM, then localizes itself using AMCL, and finally navigates autonomously to a goal using the Nav2 stack.

---

## Overview

The system is built using:

- **ROS2 (Humble)**
- **SLAM Toolbox** – Mapping
- **AMCL** – Probabilistic Localization
- **Nav2 Stack** – Path Planning & Navigation
- **Gazebo / Isaac Sim** – Simulation Environment
- **RViz2** – Visualization

The robot performs:

1. Online mapping  
2. Map saving  
3. Localization on saved map  
4. Autonomous path planning  
5. Goal-based navigation  

---

## Project Features

✔ Custom Maze Simulation World  
✔ Real-Time SLAM Mapping  
✔ Occupancy Grid Map Saving  
✔ AMCL Localization  
✔ Nav2 Global & Local Planning  
✔ Autonomous Goal Navigation  
✔ RViz2 Visualization  

---

## System Requirements

- Ubuntu 22.04
- ROS2 Humble
- Nav2 Stack
- SLAM Toolbox
- Gazebo Fortress or Isaac Sim

---

# Phase 1 — Mapping (SLAM)

In this phase, the robot generates a map of the environment using SLAM Toolbox.

---

## Step 1 — Build Workspace

```bash
mkdir -p ~/ackermann_ws/src
cd ~/ackermann_ws
colcon build
source install/setup.bash