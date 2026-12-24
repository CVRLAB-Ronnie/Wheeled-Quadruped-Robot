# Wheeled-Quadruped-Robot
ROS 2 and Gazebo-based simulation of a wheeled quadruped robot with terrain classification and fuzzy control.
This project focuses on a four-legged robotic platform equipped with wheels at the end of each leg, enabling both **legged locomotion** and **wheeled locomotion**. The robot is designed to explore locomotion strategies, terrain perception, and control methods for navigating different environments.

## Robot Overview

![Wheeled Quadruped Robot in RViz2](images/robot_rviz.png)

*Visualization of the wheeled quadruped robot model in ROS 2 RViz2.*

The robot features four articulated legs, each equipped with a wheel, providing a total of **16 degrees of freedom (12 leg joints and 4 wheel joints)**.

## Physical Robot Experiments

The following videos demonstrate the legged and wheeled locomotion capabilities of the physical robot.

### Legged Locomotion

- **![Walking without self-balancing and path correction](images/Walking%20without%20self-balancing%20and%20path%20correction_s.gif)**

  This experiment serves as a baseline for evaluating the stability and path deviation of the robot during legged locomotion without self-balancing and path correction.

- **![Walking with self-balancing and path correction](images/Walking%20with%20self-balancing%20and%20path%20correction_s.gif)**

  This experiment demonstrates the use of self-balancing and path correction to maintain body stability and the intended walking direction.

### Wheeled Locomotion

- **![Wheeled locomotion with fuzzy control](images/Wheeled%20locomotion%20with%20fuzzy%20control_s.gif)**

  This experiment demonstrates fuzzy control for path correction by adjusting the speeds of the left and right wheels during wheeled locomotion.

## Repository Contents

The following ROS 2 package is currently available:

**`robot_description`**

- Robot model defined using URDF/Xacro.
- 3D mesh files for robot visualization.
- ROS 2 launch file for displaying the robot in RViz2.
- RViz2 visualization configuration.


## Project Status
The robot description and RViz2 visualization are currently available. Additional source code, simulation environments, and documentation will be added in future updates.
