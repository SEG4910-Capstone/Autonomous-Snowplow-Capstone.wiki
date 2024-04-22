# 1. Motor Control

# 2. Remote Control
This component involves using an Xbox controller to transmit commands wirelessly and process them in ROS into command signals for manually operating the snowplow. 

The following github issues cover the various tasks related to this component (in this case it is one main issue divided into sub-issues): 
* [Write a driver that converts the received xbox input data (through i2c) into cmd_vel commands for ROS control](https://github.com/SEG4910-Capstone/ros-workspace/issues/22) 
  * [Look into I2C Communication Protocol and Find I2C Library to Use on Jetson Xavier](https://github.com/SEG4910-Capstone/ros-workspace/issues/23)
  * [Write Driver for Reading Data from I2C Lines between [esp32 + xbox controller] and [jetson]](https://github.com/SEG4910-Capstone/ros-workspace/issues/29)
  * [Write a ROS node that translates the the received information and publishes a joystick msg](https://github.com/SEG4910-Capstone/ros-workspace/issues/24)
  * [Create Launch Files for the Joystick ROS node and the teleop_twist_joy node for converting xbox data to cmd_vel signals](https://github.com/SEG4910-Capstone/ros-workspace/issues/30)


The relevant code for remote control (i.e., `xbox_remote_control` ros package) can be found in the following repository: https://github.com/SEG4910-Capstone/xbox_remote_control

# 3. Simulation