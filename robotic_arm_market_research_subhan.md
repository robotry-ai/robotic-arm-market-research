# Market Research: Robotic Arms (Focus on 5-DOF Arms)

## 1. Market Overview

The industrial robotics market continues to grow. According to the
International Federation of Robotics (IFR):

-   Around 542,000 industrial robots were installed worldwide in 2024.
-   Installations reached approximately 603,000 in 2025, taking the
    global operating stock above 5 million.
-   Collaborative robots accounted for around 66,000 installations in
    2025.
-   India recorded approximately 10,500 installations, an increase of
    15%.

These figures show the growing use of robots in manufacturing and
automation. The availability of lower-cost robot arms is also
increasing, particularly from manufacturers in China.

## 2. Common Robot Arm Configurations

The number of degrees of freedom (DOF) determines how many independent
movements a robot arm can make.

  -----------------------------------------------------------------------
  DOF                     Common type or example  Typical applications
  ----------------------- ----------------------- -----------------------
  4                       SCARA arms              Pick-and-place and flat
                                                  assembly tasks

  5                       UFACTORY xArm 5,        Education, research and
                          Interbotix arms         light pick-and-place

  6                       Industrial articulated  Assembly, welding and
                          arms and cobots         general-purpose
                                                  handling

  7                       Franka Research 3, xArm Research and tasks
                          7                       requiring more
                                                  flexibility
  -----------------------------------------------------------------------

A 6-DOF arm can control both the position and orientation of its tool in
three-dimensional space. A 5-DOF arm has less freedom to control tool
orientation, but it can still perform many tasks.

For applications using a symmetric tool, such as a basic gripper or
suction cup, full six-axis orientation may not be necessary. In these
cases, a 5-DOF design can be a simpler and lower-cost option.

## 3. Examples of Robotic Arms in the Market

The following table compares selected industrial, collaborative,
research and educational arms. Specifications are indicative and should
be confirmed using the latest manufacturer datasheets before final
submission.

  -------------------------------------------------------------------------------------
  Robot arm             DOF      Payload        Reach   Repeatability Main application
  ------------ ------------ ------------ ------------ --------------- -----------------
  FANUC LR                6         7 kg       717 mm        ±0.01 mm Compact
  Mate 200iD                                                          industrial
                                                                      automation

  KUKA KR 6               6         6 kg       901 mm        ±0.03 mm Small-part
  R900 AGILUS                                                         handling

  Universal               6         5 kg       850 mm        ±0.03 mm Collaborative
  Robots UR5e                                                         automation

  Universal               6      12.5 kg     1,300 mm        ±0.05 mm Handling heavier
  Robots UR10e                                                        loads

  FANUC                   6        10 kg     1,249 mm        ±0.04 mm Collaborative
  CRX-10iA                                                            applications

  Franka                  7         3 kg       855 mm         ±0.1 mm Robotics research
  Research 3                                                          

  UFACTORY                5         3 kg       700 mm         ±0.1 mm Education and
  xArm 5                                                              light automation

  UFACTORY                6         5 kg       700 mm         ±0.1 mm General-purpose
  xArm 6                                                              automation

  Interbotix              5         50 g       450 mm            5 mm Education and
  PincherX 150                                                        basic experiments

  Interbotix              5        100 g       450 mm          2.5 mm Education and
  ReactorX 150                                                        research

  Interbotix              5        200 g       550 mm            1 mm Desktop research
  WidowX 200                                                          

  Dobot                   4        500 g       320 mm          0.2 mm Education and
  Magician                                                            demonstrations

  Epson T3                4         3 kg       400 mm        ±0.02 mm SCARA-based
                                                                      assembly
  -------------------------------------------------------------------------------------

*Note: Payload, reach and repeatability values can vary by model version
and specification source. Verify each value against the relevant
manufacturer's documentation.*

## 4. Why Different Types of Arms Are Used

-   **Industrial arms:** Designed for speed, accuracy and continuous
    operation in manufacturing environments.
-   **Collaborative arms (cobots):** Designed to work near people when
    the required risk assessment and safety measures are in place. They
    are often used for flexible production and smaller automation tasks.
-   **Low-cost 5-DOF arms:** Common in education, research and light
    automation. They are suitable for tasks that do not require complete
    control of tool orientation.

UFACTORY lists the xArm 5 as a 5-DOF arm with a 3 kg payload and 700 mm
reach. Interbotix also provides 5-DOF arm platforms intended for
education and research.

## 5. 5-DOF vs 6-DOF: Selection Considerations

  -----------------------------------------------------------------------
  Factor                  5-DOF arm               6-DOF arm
  ----------------------- ----------------------- -----------------------
  Movement                Five independent axes   Six independent axes

  Tool orientation        More limited            Greater control

  Mechanical complexity   Generally lower         Generally higher

  Suitable tasks          Basic pick-and-place    Tasks needing varied
                          and handling            tool orientations

  Cost                    Can be lower            Can be higher
  -----------------------------------------------------------------------

A 5-DOF arm may be suitable when the task has limited orientation
requirements. A 6-DOF arm is a better choice when the tool must approach
objects from many different angles.

## 6. ROS 2 Support

ROS 2 support is important for simulation, motion planning and
integration with other robotic systems.

-   **Interbotix:** Provides ROS packages for its X-Series arms, along
    with simulation resources.
-   **UFACTORY xArm:** Provides ROS and ROS 2 software support for its
    arm range.
-   **Universal Robots:** Provides ROS 2 driver support through the
    Universal Robots ROS 2 Driver project.
-   **Franka:** Provides software resources for research and ROS-based
    development; compatibility should be checked for the specific robot
    and ROS 2 distribution.

Before selecting an arm, check the availability of a maintained ROS 2
package, robot description files (URDF), simulation support and MoveIt 2
configuration.

## 7. Relevance to the Internship Project

For a project involving a 5-DOF arm mounted on a four-wheel mobile
robot, the arm should be selected based on the required payload, reach,
weight, cost and available ROS 2 support.

The arm's weight and the position of its centre of mass will affect the
stability of the mobile platform. The mounting structure should
therefore be strong enough to support the arm, and the robot should
remain stable while the arm is moving or carrying an object.

A 5-DOF arm is worth considering if the planned tasks mainly involve
pick-and-place or simple object handling. The final choice should be
made after defining the required payload, working range and end-effector
orientation.

## References

1.  International Federation of Robotics (IFR), [Global Robot Demand in
    Factories Doubles Over 10
    Years](https://ifr.org/ifr-press-releases/news/global-robot-demand-in-factories-doubles-over-10-years),
    25 September 2025.
2.  IFR, [President's Report
    3/2026](https://ifr.org/news/presidents-report-by-jane-heffner-3-2026/1).
3.  UFACTORY, [xArm specifications](https://www.ufactory.cc/pages/xarm).
4.  Trossen Robotics / Interbotix, [X-Series Arm
    Specifications](https://docs.trossenrobotics.com/interbotix_xsarms_docs/specifications.html).
5.  Universal Robots, [Universal Robots ROS 2
    Driver](https://github.com/UniversalRobots/Universal_Robots_ROS2_Driver).
6.  Manufacturer datasheets and documentation for FANUC, KUKA, Franka,
    Epson and Dobot. Add the exact datasheet links used to verify their
    specifications before final submission.
