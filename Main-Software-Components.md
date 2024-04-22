# 1. Motor Control
[Motor controller repository](https://github.com/SEG4910-Capstone/motor-controller) <br>
This component revolved around developing a custom hardware interface for the HDC2460 motor controller. It's purpose is to translate commands from ros2_control into a format that the motor controller understands, which in this case is through serial communication.

The following are the relevant GitHub issues that were used to track the completion of this task:
* [Write a driver for the HDC2460](https://github.com/SEG4910-Capstone/ros-workspace/issues/28)
* [Hardware interface/driver for HDC2460](https://github.com/SEG4910-Capstone/ros-workspace/issues/20)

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
[Simulation package repository](https://github.com/SEG4910-Capstone/ros-workspace/tree/main/src/snowplow)
For the simulation many different components were required. This was broken down into many small incremental steps as can be observed in the following issues.
### Simulated Plow movement: 
<br/>
[Issue 18](https://github.com/SEG4910-Capstone/ros-workspace/issues/18)
<br/>
[Issue 17](https://github.com/SEG4910-Capstone/ros-workspace/issues/17)
<br/>
[Issue 16](https://github.com/SEG4910-Capstone/ros-workspace/issues/16)
<br/>
[Issue 15](https://github.com/SEG4910-Capstone/ros-workspace/issues/15)
<br/>
[Issue 14](https://github.com/SEG4910-Capstone/ros-workspace/issues/14)
<br/>
[Issue 13](https://github.com/SEG4910-Capstone/ros-workspace/issues/13)
<br/>
[Issue 12](https://github.com/SEG4910-Capstone/ros-workspace/issues/12)
<br/>
[Issue 11](https://github.com/SEG4910-Capstone/ros-workspace/issues/11)<br/>
[Issue 10](https://github.com/SEG4910-Capstone/ros-workspace/issues/10)
<br/>
[Issue 2](https://github.com/SEG4910-Capstone/ros-workspace/issues/2)
<br/>
[Issue 3](https://github.com/SEG4910-Capstone/ros-workspace/issues/3)
<br/>


### Launch management
<br/>

[Issue 5](https://github.com/SEG4910-Capstone/ros-workspace/issues/5)

<br/>

### Robot design & setup: <br/>
[Issue 9](https://github.com/SEG4910-Capstone/ros-workspace/issues/9)
<br/>
[Setting up robot footprint](https://github.com/SEG4910-Capstone/ros-workspace/issues/13)

