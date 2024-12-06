# 1. Motor Control
[Motor controller repository](https://github.com/SEG4910-Capstone/motor-controller) <br>
[Motor Control Development Documentation](https://github.com/SEG4910-Capstone/Autonomous-Snowplow-Capstone/wiki/Motor-Control-Development-Documentation)<br>
This component revolved around developing a custom hardware interface for the HDC2460 motor controller. It's purpose is to translate commands from ros2_control into a format that the motor controller understands, which in this case is through serial communication.

The following are the relevant GitHub issues that were used to track the completion of this task:
* [Write a driver for the HDC2460](https://github.com/SEG4910-Capstone/ros-workspace/issues/28)
* [Hardware interface/driver for HDC2460](https://github.com/SEG4910-Capstone/ros-workspace/issues/20)

Further documentation regarding the motor control development its implementation can be found here: [Motor Control Development Documentation](https://github.com/SEG4910-Capstone/Autonomous-Snowplow-Capstone/wiki/Motor-Control-Development-Documentation)

The code for this component can be located in the following repository: https://github.com/SEG4910-Capstone/motor-controller


# 2. Remote Control 
[Remote control repository](https://github.com/SEG4910-Capstone/xbox_remote_control) <br>
This component involves using an Xbox controller to transmit commands wirelessly and process them in ROS into command signals for manually operating the snowplow. 

The following github issues cover the various tasks related to this component (in this case it is one main issue divided into sub-issues): 
* [Write a driver that converts the received xbox input data (through i2c) into cmd_vel commands for ROS control](https://github.com/SEG4910-Capstone/ros-workspace/issues/22) 
  * [Look into I2C Communication Protocol and Find I2C Library to Use on Jetson Xavier](https://github.com/SEG4910-Capstone/ros-workspace/issues/23)
  * [Write Driver for Reading Data from I2C Lines between [esp32 + xbox controller] and [jetson]](https://github.com/SEG4910-Capstone/ros-workspace/issues/29)
  * [Write a ROS node that translates the the received information and publishes a joystick msg](https://github.com/SEG4910-Capstone/ros-workspace/issues/24)
  * [Create Launch Files for the Joystick ROS node and the teleop_twist_joy node for converting xbox data to cmd_vel signals](https://github.com/SEG4910-Capstone/ros-workspace/issues/30)


The relevant code for remote control (i.e., `xbox_remote_control` ros package) can be found in the following repository: https://github.com/SEG4910-Capstone/xbox_remote_control

# 3. Simulation
[Simulation package repository](https://github.com/SEG4910-Capstone/ros-workspace/tree/main/src/snowplow) <br>
This component involves creating a virtual system for simulation testing. This allows us to test robot navigation and path planning, and visualize how the robot reacts in various environments.

For the simulation, many different components were required. This was broken down into many small incremental steps as can be observed in the following issues.
### Simulated Plow Movement: 
* [Setup Nav 2](https://github.com/SEG4910-Capstone/ros-workspace/issues/12)
  * [Goal setting](https://github.com/SEG4910-Capstone/ros-workspace/issues/18)
  * [Recovery behaviour](https://github.com/SEG4910-Capstone/ros-workspace/issues/17)
  * [Keep out zones](https://github.com/SEG4910-Capstone/ros-workspace/issues/16)
  * [Path planning](https://github.com/SEG4910-Capstone/ros-workspace/issues/15)
  * [SLAM](https://github.com/SEG4910-Capstone/ros-workspace/issues/14)
  * [Robot footprint](https://github.com/SEG4910-Capstone/ros-workspace/issues/13)
  * [Ensure smoothness (optional for now)](https://github.com/SEG4910-Capstone/ros-workspace/issues/19)
* [Setup robot_localization](https://github.com/SEG4910-Capstone/ros-workspace/issues/11)
* [Setup the virtual sensors](https://github.com/SEG4910-Capstone/ros-workspace/issues/10)
* [Map is not loaded automatically on slam](https://github.com/SEG4910-Capstone/ros-workspace/issues/3)
* [Some jitter observed in transforms when SLAM is running](https://github.com/SEG4910-Capstone/ros-workspace/issues/2)

### Launch Management
* [Install packages automatically](https://github.com/SEG4910-Capstone/ros-workspace/issues/5)

### Robot Design & Setup:
* [Design URDF](https://github.com/SEG4910-Capstone/ros-workspace/issues/9)

### Virtual sensors
* [Setting up virtual sensors](https://github.com/SEG4910-Capstone/ros-workspace/issues/31)

# 4. Website
[Website repository](https://github.com/SEG4910-Capstone/website) <br>
This component focused on developing a modern, responsive website for the uOttawa Autonomous Vehicles Club, designed to present updated content and align with the club’s branding while ensuring seamless navigation and scalability across devices.

The following are the relevant GitHub issues that were used to track the completion of this task:
* [Implement Prototype Design](https://github.com/SEG4910-Capstone/ros-workspace/issues/37)
* [Bug Fixing on Homepage](https://github.com/SEG4910-Capstone/ros-workspace/issues/67)
* [Bug Fixing on Partner Page](https://github.com/SEG4910-Capstone/ros-workspace/issues/68)
* [Bug Fixing for Team Page](https://github.com/SEG4910-Capstone/ros-workspace/issues/69)
* [Contact Us Page Refinement](https://github.com/SEG4910-Capstone/ros-workspace/issues/70)
* [Navigation Bar Glitch](https://github.com/SEG4910-Capstone/ros-workspace/issues/71)
* [Footer Section Bugs](https://github.com/SEG4910-Capstone/ros-workspace/issues/72)

Further documentation regarding the website development and requirements can be found here: [Website Development Documentation](https://github.com/SEG4910-Capstone/Autonomous-Snowplow-Capstone/wiki/Website-Development-Documentation)

The code for this component can be located in the following repository: https://github.com/SEG4910-Capstone/website