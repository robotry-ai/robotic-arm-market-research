# Robotic Arm Market Research

## 1. Introduction

A robotic arm is a programmable mechanical device designed to perform tasks similar to a human arm. It consists of interconnected links and joints that allow it to move objects, handle materials, and perform various automated operations.

Robotic arms are widely used in industrial automation, manufacturing, healthcare, research, and educational applications.

## 2. Project Overview

**Project Name:** Robotic Arm Market Research

**Organization:** Robotry AI

**Project Focus:** Research, analysis, and simulation of robotic arms.

This project focuses on understanding robotic arm technologies, exploring existing robotic arm designs, studying their applications, and evaluating ROS 2-based simulation.

A 5-DOF robotic arm is being used as the initial simulation platform.

## 3. What Is DOF?

DOF stands for Degrees of Freedom.

It represents the number of independent movements a robotic mechanism can perform.

Examples:

- 2-DOF: Two independent movements.
- 3-DOF: Three independent movements.
- 4-DOF: Four independent movements.
- 5-DOF: Five independent movements.
- 6-DOF: Six independent movements.

A 5-DOF robotic arm provides five independent joint movements to position and orient its end effector.

## 4. Main Components of a Robotic Arm

| Component | Description |
|---|---|
| Base | Supports the complete robotic arm. |
| Links | Mechanical structures connecting joints. |
| Joints | Allow rotational or linear movement. |
| Actuators | Generate movement in the joints. |
| End Effector | Performs tasks such as gripping or handling objects. |
| Controller | Controls the movement of the robotic arm. |
| Sensors | Provide feedback about the robot's position and environment. |

## 5. Types of Robotic Arms

### Cartesian Robot
Uses three linear axes (X, Y, and Z).

### SCARA Robot
Commonly used for assembly and pick-and-place operations.

### Articulated Robot
Uses multiple rotary joints to provide flexible movement.

### Collaborative Robot (Cobot)
Designed to work alongside humans in suitable collaborative environments.

### Spherical Robot
Uses a combination of rotary and linear movements.

## Why Choose a 5-DOF Robotic Arm?

A 5-DOF (Five Degrees of Freedom) robotic arm provides a practical balance between movement flexibility, mechanical complexity, development cost, and control requirements.

For this project, we selected a 5-DOF robotic arm as the initial platform for studying robotic arm design, simulation, and motion control.

### 1. Key Reasons for Selection

- **Balanced complexity:** Offers more flexibility than 3-DOF and 4-DOF configurations.
- **Research opportunities:** Supports the study of Forward Kinematics, Inverse Kinematics, and trajectory planning.
- **Control system development:** Provides experience with five independent joints.
- **ROS 2 compatibility:** Can be integrated with ROS 2, Gazebo Harmonic, RViz2, and ros2_control.
- **Practical applications:** Suitable for educational robotics, pick-and-place operations, material handling, and laboratory automation.

### 2. DOF Comparison

| Configuration | General Capability |
|---|---|
| 3-DOF | Basic positioning |
| 4-DOF | Positioning with additional orientation control |
| 5-DOF | Extended positioning and orientation flexibility |
| 6-DOF | Greater flexibility for controlling position and orientation |

### 3. Our 5-DOF Robotic Arm Configuration

The current simulation consists of five independent joints:

| Joint | Joint Type | Movement |
|---|---|---|
| Joint 1 | Base | Yaw |
| Joint 2 | Shoulder | Pitch |
| Joint 3 | Elbow 1 | Pitch |
| Joint 4 | Elbow 2 | Pitch |
| Joint 5 | Wrist | Roll |

### 4. Why Not 6-DOF?

A 6-DOF robotic arm provides greater end-effector orientation flexibility. However, it also introduces another joint, increasing mechanical and control complexity.

For our initial research and simulation, a 5-DOF configuration provides a useful starting point. The final configuration should depend on the application's requirements.



# Research 02: Lynxmotion LSS 5-DOF Robotic Arm – Product Study

## 1. Introduction

As part of our robotic arm market research at Robotry AI, we studied the Lynxmotion LSS 5-DOF Robotic Arm.

Lynxmotion is a robotics manufacturer offering modular robotic platforms and components. Its LSS 5-DOF robotic arm is an example of an articulated robotic manipulator designed for educational, experimental, and research applications.

## 2. Product Overview

**Product Name:** Lynxmotion LSS 5-DOF Robotic Arm  
**Manufacturer:** Lynxmotion  
**Product Series:** SES V2  
**Robot Configuration:** Articulated Robotic Arm  
**Degrees of Freedom:** 5 DOF + Gripper

## 3. Mechanical Architecture

The robotic arm consists of five primary rotational joints and a gripper mechanism.

Its mechanical structure uses modular brackets, servo motors, connecting links, and mounting components.


### Joint Identification

![Lynxmotion LSS 5-DOF Joint Configuration](Robotics%20Arm.png)

## 4. Actuator Technology

The robotic arm uses Lynxmotion Smart Servos (LSS).

These actuators support position control and provide feedback information, including position, voltage, temperature, and other operating parameters.

## 5. Technical Features

- Five independent robotic joints.
- Smart Servo actuator technology.
- Modular mechanical construction.
- Feedback-based servo control.
- Gripper mechanism for object handling.
- Support for robotic experimentation and development.

## 6. ROS 2 Integration

We also explored the ROS 2 support provided for the Lynxmotion robotic arm.

The ROS 2 implementation provides a useful reference for understanding robot description, joint control, visualization, and simulation.

This can help us evaluate how an existing commercial robotic arm is integrated into a ROS 2 development environment.

## 7. Research Observations

From this product study, we identified several important areas for our own robotic arm development:

1. Mechanical arrangement of five rotational joints.
2. Selection of actuators based on joint torque requirements.
3. Smart Servo communication and feedback.
4. Robot description using URDF.
5. ROS 2-based visualization and simulation.
6. Joint control and motion planning.

## 8. Relevance to Our Project

The Lynxmotion LSS 5-DOF robotic arm serves as a reference platform for our ongoing 5-DOF robotic arm research.

Studying its mechanical architecture, actuator technology, and ROS 2 integration will help us understand existing solutions and identify potential improvements for our own robotic arm.

## 9. Reference

Official Documentation:

https://wiki.lynxmotion.com/info/wiki/lynxmotion/view/ses-v2/ses-v2-arms/lss-5dof-arm/



We selected a 5-DOF robotic arm as our initial research platform because it provides a useful combination of functionality, flexibility, and manageable complexity.

The project will help us understand robotic arm architecture, joint control, kinematics, simulation, and potential real-world applications.

# Research 03: Festo TentacleGripper – Bio-inspired Soft Robotic Gripper

## 1. Introduction

As part of our robotics research at Robotry AI, we explored the Festo TentacleGripper, a bio-inspired robotic gripping system developed by Festo.

The TentacleGripper is inspired by the natural movement and gripping mechanism of an octopus tentacle.

Unlike conventional robotic grippers that use rigid mechanical fingers, this system uses a flexible silicone structure to handle objects gently.

This research focuses on understanding its working principle, pneumatic actuation, suction-based gripping mechanism, and potential applications in robotics and automation.

## 3. Mechanical Architecture

The Festo TentacleGripper uses a flexible silicone structure
inspired by the tentacles of an octopus.

### 3.1 TentacleGripper Overview

![Festo TentacleGripper](bionicmotionrobot-octopusgripper-00513-festo~1_h820.webp)

*Figure 1: Festo TentacleGripper – Overall Design*

### 3.2 Suction Cup Mechanism

![Festo TentacleGripper Suction Cups](bionics-octopusgripper-detail-00029-festo_h820.webp)

*Figure 2: Detailed View of the Suction Cup Mechanism*

### 3.3 Bionic Cobot Integration

![Festo Bionic Cobot](bionics-bioniccobot-octopusgripper-00592-festo~1_w1320.webp)

*Figure 3: TentacleGripper Integrated with BionicCobot*

## 2. Product Overview

**Product Name:** Festo TentacleGripper  
**Manufacturer:** Festo  
**Technology:** Soft Robotics  
**Working Principle:** Pneumatic Actuation and Vacuum Gripping  
**Design Inspiration:** Octopus Tentacle  
**Main Material:** Silicone

## 3. Mechanical Architecture

The TentacleGripper consists of a flexible silicone structure designed to bend and wrap around objects.

Its structure includes:

- Flexible silicone tentacle.
- Two rows of suction cups.
- Pneumatic connection.
- Vacuum-based gripping mechanism.

The flexible structure allows the gripper to adapt to objects with different shapes.

## 4. Working Principle

The TentacleGripper operates using a combination of pneumatic actuation and vacuum gripping.

### Step 1: Pneumatic Actuation

When compressed air is supplied to the silicone structure, the tentacle bends inward.

### Step 2: Object Wrapping

The flexible tentacle wraps around the object, creating a form-fitting grip.

### Step 3: Suction Mechanism

Two rows of suction cups are integrated into the inside of the silicone tentacle.

The smaller suction cups near the tip work passively, while vacuum can be applied to the larger suction cups.

### Step 4: Object Holding

The vacuum helps the suction cups adhere to the object, allowing the gripper to hold objects of different shapes securely.

## 5. Key Technical Features

- Flexible silicone construction.
- Pneumatic actuation.
- Vacuum-based gripping.
- Two rows of integrated suction cups.
- Adaptability to objects with different shapes.
- Gentle object handling.
- Bio-inspired mechanical design.

## 6. Soft Robotics and Human-Robot Collaboration

One important application of the TentacleGripper is its potential use in safe human-robot collaboration.

Due to its soft silicone structure, it can grip objects gently.

Festo has tested this gripper with two pneumatic lightweight robots:

1. BionicMotionRobot
2. BionicCobot

These robots are designed with flexible kinematics and variable stiffness.

This approach has potential for collaborative workspaces where robots and humans interact directly.

## 7. Research Observations

From this product study, we identified several important concepts:

1. Bio-inspired robotic design.
2. Soft robotic structures.
3. Pneumatic actuation.
4. Vacuum-based gripping.
5. Adaptive gripping mechanisms.
6. Object handling using flexible materials.
7. Human-robot collaboration.

## 8. Relevance to Our Robotic Arm Project

The Festo TentacleGripper provides an interesting reference for exploring alternative end-effector designs.

Our current robotic arm research focuses on conventional robotic joints and gripper mechanisms.

Studying this technology helps us understand how flexible gripping mechanisms can improve object handling, especially when working with objects of different shapes and sizes.

In the future, we can explore the possibility of integrating a soft robotic gripper with our 5-DOF robotic arm.

## 9. Conclusion

The Festo TentacleGripper demonstrates how biological principles can be applied to robotic engineering.

Its combination of pneumatic actuation, flexible silicone construction, and vacuum-based gripping provides an alternative to conventional rigid grippers.

This research expands our understanding of robotic end-effectors and introduces new possibilities for developing adaptive and flexible robotic gripping systems.

## 10. Reference

**Official Documentation:**  
https://www.festo.com/us/en/e/about-festo/research-and-development/bionic-learning-network/bionic-grippers-and-soft-robots/tentaclegripper-id_33321/

**Manufacturer:** Festo


