# LiDAR-Inertial Odometry: RKO-LIO vs Point-LIO

**Introduction to Robotics and Intelligent Systems — Odometry Assignment**

**Combination 11 | LiDAR-Based Odometry**
# LiDAR-Inertial Odometry: RKO-LIO vs Point-LIO

**Introduction to Robotics and Intelligent Systems — Odometry Assignment**

**Combination 11 | RKO-LIO + Point-LIO**

## Running Experiments

### RKO-LIO
<img width="1213" height="937" alt="image" src="https://github.com/user-attachments/assets/2b1bef93-b354-4c5b-9e39-3e6dd0d272ae" />


### Point-LIO
<img width="1404" height="864" alt="image" src="https://github.com/user-attachments/assets/b92d9ce4-2c2c-4a97-a6fc-6d101c8a3f81" />

<img width="1368" height="859" alt="image" src="https://github.com/user-attachments/assets/ab0aeccb-890f-42f2-9364-2331c36578fc" />

---

## Project Overview

This project implements and evaluates two LiDAR-Inertial Odometry (LIO) methods, RKO-LIO and Point-LIO, using real-world sensor data from the Oxford Spires dataset.

This project implements and evaluates two LiDAR-Inertial Odometry (LIO) methods, **RKO-LIO** and **Point-LIO**, using real-world sensor data from the Oxford Spires dataset.

The main objective is to understand, configure, run, and compare two research-based odometry systems, examining how they estimate sensor motion by combining LiDAR measurements and IMU data.

## 1. Algorithms

### RKO-LIO

RKO-LIO is a LiDAR-Inertial Odometry method designed to estimate motion by integrating LiDAR and IMU measurements.

- Implementation: [PRBonn/rko_lio](https://github.com/PRBonn/rko_lio)

### Point-LIO

Point-LIO is a tightly coupled LiDAR-Inertial Odometry framework that processes individual LiDAR points and incorporates IMU measurements for motion estimation.

- Implementation: [Point-LIO ROS 2](https://github.com/dfloreaa/point_lio_ros2)

## 2. Experimental Dataset

Both algorithms were evaluated using the Oxford Spires dataset.

| Parameter | Configuration |
|---|---|
| Dataset | Oxford Spires |
| Sequence | `2024-03-12-keble-college-02` |
| Sensor setup | LiDAR + IMU |
| Middleware | ROS 2 Humble |
| Operating system | Ubuntu 22.04 (WSL2) |
| Execution environment | Docker |
| Visualization | RViz2 |

## 3. System Environment

- **Processor:** Intel Core i7-1265U
- **Memory:** 32 GB RAM
- **Operating system:** Windows with WSL2 Ubuntu 22.04
- **Robotics framework:** ROS 2 Humble
- **Containerization:** Docker

## 4. Running Experiments

Both implementations were configured for the Oxford Spires sequence and integrated into the ROS 2 environment.

### RKO-LIO

The RKO-LIO implementation was configured and executed using the Oxford Spires dataset. Its estimated trajectory and LiDAR mapping output were examined.

**Running result:**

![RKO-LIO running result](docs/images/rko_lio_running.png)

### Point-LIO

Point-LIO was configured and executed using the same dataset. During integration, the LiDAR subscription QoS configuration was adjusted to support reliable communication with the dataset publisher.

The estimated trajectory and point-cloud visualization were inspected in RViz2.

**Running result:**

![Point-LIO running result](docs/images/point_lio_running.png)

## 5. Challenges and Technical Work

Several practical challenges were addressed during implementation:

- Configuring both research implementations for the Oxford Spires dataset.
- Integrating the algorithms into ROS 2 Humble.
- Resolving LiDAR publisher and subscriber QoS compatibility in Point-LIO.
- Handling timestamp consistency during repeated dataset playback.
- Configuring RViz2 for trajectory and point-cloud visualization.
- Extracting and preparing estimated trajectories for evaluation.

## 6. Evaluation and Comparison

The two algorithms were examined using their estimated trajectories and available ground-truth data.

The evaluation focuses on:

- **Absolute Pose Error (APE):** Measures the difference between estimated and reference poses.
- **Relative Pose Error (RPE):** Measures relative motion estimation error over a specified interval.
- **Trajectory consistency:** Examines how consistently each algorithm estimates the sensor's movement.
- **Mapping behavior:** Examines the resulting point-cloud representation.

Detailed experimental results, analysis, and discussion are provided in the final report.

## 7. Repository Structure

```text
Robotics-odometry/
│
├── src/
│   ├── rko_lio/
│   │   └── config/
│   │       └── oxford_spires.yaml
│   │
│   └── point_lio/
│       ├── config/
│       │   └── oxford_spires.yaml
│       └── launch/
│           └── mapping_oxford_spires.launch.py
│
├── results/
│   └── final_report/
│       └── odometry_assignment_v2.pdf
│
├── docs/
│   └── images/
│       ├── rko_lio_running.png
│       └── point_lio_running.png
│
└── README.md
