## Client Meeting #1 (09/03/24 - 3:00pm)

### Meeting Agenda
* Updates regarding software 
* Updates on the club side

## Software Update
Project broken down to 3 subprojects
* Remote control
* Motor controller
* Simulation

### Remote Control 
For manual remote control of the snowplow, a wireless solution is required. Currently looking into ESP32 with xbox controller that transmits information to the main computer using i2c. Working with a member of the club Danny. Assigned to Mohannad and Deborah

### Motor controller
HDC26460 motor requires a custom motor controller to interface with ROS , specifically using ros2_control library. A hardware interface needs to be written for the ros2_control library that translates the incoming signals into something the motor controller can understand. Assigned to Harieshan and Kavin from the club.

### Simulation
An accurate simulation of the robot with all the expected algorithm and packages is needed. To achieve this, navigation2 library is used. Assigned to Joon, Samuel, and Azan. This simulation project is further divided into 
- URDF
- Robot footprint 
- Path planning
- Recovery behaviour
- Keep out zones
- SLAM
- Sensor fusion

## Club updates
Mechanical design is being finalized. By the end of March, they will start building and should have the physical robot complete sometime in the summer term.