## Client Meeting #4 (23/03/24 - 3:30pm)

### Meeting Agenda
* Updates regarding software 
* Updates on the club side

## Software Update
### Remote Control 
We have made progress going through I2C communication principles and various library options in linux. We faced some issues initially with hardware setup, particularly for the jetson xavier. These issues were eventually resolved with the help of extra hardware components provided by the club (e.g., external keyboard and cables). Moreover, we faced issues with package dependencies. We will continue troubleshooting these problems and start testing with the xbox controller this week. Next step is converting the xbox controller data into joy message format and sending it through ROS topics (using sensor msgs joy topic and teleop_twist_joy to convert into control commands (cmd_vel topic) ) for control. 

### Motor controller
Progress has been made by reading through the [motor documentation](https://www.roboteq.com/docman-list/motor-controllers-documents-and-files/documentation/user-manual/272-roboteq-controllers-user-manual-v21/file) to learn how to submit commands in serial to the motor, and successfully sent a command to make it rotate. An issue was encountered where despite writing a seemingly valid command to make the motor rotate, we were unable to achieve the intended result. After much diving into the issue through debugging, we discovered the issue was in fact not a result of any code errors, but was because there was a manual lock enabled on the motor itself. This brought attention to the gap between hardware and software, and how both areas require a lot of focus and attention. Currently, we working on developing the hardware interface.

### Simulation
Simulation of the robot with all the sensors (Lidar, IMU, GPS, encoder) and SLAM implemented. An accurate URDF, to scale model is under development. Next step, path planning and keep out zones.

## Club updates
Mechanical design has been approved and construction will begin soon.