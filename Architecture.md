# Software and Hardware Architecture
## Hardware Architecture
![Hardware_Software Interaction Diagram(2)](https://github.com/SEG4910-Capstone/Autonomous-Snowplow-Capstone/assets/67022316/a51a1c73-76e6-4059-aafc-ab8842669845)
https://lucid.app/lucidchart/4f78608a-6b55-4d57-a6cd-5b4051c90d1f/edit?viewport_loc=548%2C-1397%2C2928%2C1357%2C0_0&invitationId=inv_e0c71f44-8e2b-4572-9320-62e7bf08ef49 
<br>
As observed by the image above, the sensors feed information into the main computer which uses that information to process and generate signals to the motor controller. The motor controller then controls the power going through the motors to move the vehicle. For other inputs, there is the xbox controller and the estop. The xbox controller is used for manual (remote) control of the vehicle and the estop is there to kill power to the motor, stopping the vehicle in emergencies. 
<br>

## Software Architecture
![Capstone Package View](https://github.com/SEG4910-Capstone/Autonomous-Snowplow-Capstone/assets/67022316/9e89f507-f9c1-49c1-a8f5-171f6aed22a4)
https://lucid.app/lucidchart/7f2668e8-1a73-4a9a-8676-0b375681cd0a/edit?viewport_loc=-2484%2C-2277%2C4567%2C2116%2C0_0&invitationId=inv_9f5d182a-b1f3-4c0c-8b2f-c8437a9adf86 
<br>
In our software, there are three major different areas that are colour coded and labelled in the legend as shown. The _external controls_ blocks (in red) are packages/nodes that are related to transmitting/receiving information from components outside of the computing device. The _virtual simulation_ blocks (in green) are packages/nodes that, as the name suggests, relate to simulation of the robot and environment. Lastly, the _processing_ blocks (in blue) are packages/nodes that handle the processing of the data. Examples of these include path planning, behaviour trees, and SLAM.
<br>

## Software-Hardware Architecture
![Hardware_Software View(1)](https://github.com/SEG4910-Capstone/Autonomous-Snowplow-Capstone/assets/67022316/3f75eb19-5401-40ee-8178-1a7d8cb5ea2b)
https://lucid.app/lucidchart/04e86a3a-b3f4-46df-b1a3-34dbb0103b4b/edit?invitationId=inv_7da3c146-63a8-4745-ae50-b6c5e0e655e1
<br>
This view shows how the software and hardware are communicating with each other to make the snowplow vehicle run manually and autonomously. The sensors bring in information about the environment which is translated by the sensor drivers which can be found here https://github.com/SEG4910-Capstone/ros-workspace/tree/main/src. The encoder does not directly communicate with the main PC but instead through the motor controller which passes information into the motor_controller package. The information gathered in the sensor goes through all the various packages to generate a virtual map of its surroundings and runs the path planning algorithm when given a goal destination. The generated path is then translated and sent to the ros2_control package which goes to our motor control driver, sending commands that the HDC2460 controller can understand (https://github.com/SEG4910-Capstone/motor-controller/tree/5b1aa8e7d0efea6bf5e436281ed6eef85f95ffd5). For manual (remote) control, the xbox controller inputs (commands) are trasnmitted wirelessly to the ESP32 and then sent to the computer through the I2C lines. These commands are then parsed and translated to Joy message type and then into standard cmd_vel signals (using teleop_twist_joy node), which are finally passed into the motor_control package through the ros2_control nodes (https://github.com/SEG4910-Capstone/xbox_remote_control).

### Hardware component information:
https://github.com/SEG4910-Capstone/Autonomous-Snowplow-Capstone/wiki/Hardware-Documentation
