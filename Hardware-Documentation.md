# LIDAR
https://ouster.com/products/hardware/os0-lidar-sensor <br>
https://github.com/ouster-lidar/ouster-ros <br>
The ouster os0 360 lidar scans the environment around, providing a pointcloud map. This pointcloud will need to converted a laser scan output for the path planning algo as it is unable to compute paths for 3d spaces. It will interface with the main computer using an ethernet port, powered by a 24VDC power supply. 

# IMU(inertia measurement unit)
https://www.sbg-systems.com/wp-content/uploads/Ellipse_Series_Leaflet.pdf
This is our inertial measurement unit, these are the primary uses and features:
It has 3 primary hardware components that make up the imu. 3 Axis Gyroscopes, 3 Axis Magnetometers, 3 Axis Accelerometers.
* Accelerometers read the acceleration it is currently moving at
* The gyroscopes is used to measure the angle at which the system is currently at
* Magnetometers measures the forces currently acting on it.

The IMU model being used is the Ellispe-N:

![image](https://github.com/SEG4910-Capstone/Autonomous-Snowplow-Capstone/assets/71093667/70ebf2ff-2cda-4332-9d06-2bd1b6916526)


# MOTORS
![image](https://github.com/SEG4910-Capstone/Autonomous-Snowplow-Capstone/assets/67022316/837f4df0-908f-4d03-bbfa-321336fcd68e)
![image](https://github.com/SEG4910-Capstone/Autonomous-Snowplow-Capstone/assets/67022316/677a97bd-93a3-4ae1-88e7-a55754a53419)
Motor operates at 24VDC with no builtin encoders. There are four wires coming out from the motor where two are for VCC, GND, and two other wires for brake control. The brake operates using a electromagnetic mechanism, thus the wires for controlling the physical brakes. In our case, the brakes will not be incorporated in the software control. 

# MOTOR CONTROLLER
https://www.roboteq.com/docman-list/motor-controllers-documents-and-files/documentation/user-manual/272-roboteq-controllers-user-manual-v21/file <br>
https://www.roboteq.com/docman-list/motor-controllers-documents-and-files/documentation/datasheets/hdc24xx-datasheet/847-hdc24xx-datasheet-1/file <br>
https://www.roboteq.com/microbasic-reference <br>
The HDC2460 motor controller must interface with the main computer using ros2_control. For ros2_control to send commands to this controller, a driver is required to translate the incoming ros commands to something the controller can understand. So, there are two components to this problem. First, a custom ros2_control hardware interface and second, the driver between the hardware interface and the motor controller itself. <br>

The the following provides some information into what kind of input the motor controller is expecting which will help us to write the driver. <br>
![image](https://github.com/SEG4910-Capstone/Autonomous-Snowplow-Capstone/assets/67022316/e58dc215-b819-4d29-a3a8-261a2f93cd3a) <br>
As provided by the example above, the serial syntax is provided with each function with the expected return values. <br>
![image](https://github.com/SEG4910-Capstone/Autonomous-Snowplow-Capstone/assets/67022316/b7e4e3bd-1692-46ed-bd2d-796f5c39ec02) <br>
Each command sent to the motor must be terminated with "\r" for it to understand the input was finished. Additionally, the motor controller runs on a 1 second watchdog timer so if no commands are sent for over a second, it will terminate the action of the last sent command. <br>

# ENCODERS

In order to read the current position values of the wheels, and from that the velocity, a quadrature encoder is being used. The following documentation is what was used in order to correctly wire the encoder to the HDC2460 motor controller. <br>

![image](https://github.com/user-attachments/assets/df8f4e3c-199f-4ea1-ba06-91159dd4a5ea)

1a and 1b refer to A+ and B+ respectively, and similarly 2a and 2b refer to A- and B- respectively. <br>

![image](https://github.com/user-attachments/assets/4a03f8f9-ab91-4230-895f-f7caa51986db)

From these two diagrams, the following wire/port pairs were determined: <br>

![image](https://github.com/user-attachments/assets/9a0be31b-f51c-48bc-8b32-36fc20e34bf3)

The following image shows the wiring on the actual motor controller: <br>

![image](https://github.com/user-attachments/assets/0976c82a-d7ff-4378-a7e4-cb20e62d82a3)


# MIRCRO CONTROLLERS(ESP32)
The esp32 will be used for the remote control of the snowplow. We are using the i2c protocol to communicate between the jetson xavier (main computer) and the esp32 microcontroller. The esp will receive control signals from an xbox controller which will then be forwarded to the main computer through the GPIO pins, followed by the custom ros node that will unpack the information received into ros specific data type of sensor_msgs/Joy. <br>

The following library will be used on the jetson xavier to read the incoming data through the i2c procotol. <br>
https://github.com/amaork/libi2c <br>

some notable features for the choice of using the ESP32 controller:
![image](https://github.com/SEG4910-Capstone/Autonomous-Snowplow-Capstone/assets/71093667/ae4487b1-6564-4b9a-83ef-2e7157bc8e44)




