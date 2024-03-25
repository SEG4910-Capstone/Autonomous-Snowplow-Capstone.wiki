# LIDAR
https://ouster.com/products/hardware/os0-lidar-sensor <br>
https://github.com/ouster-lidar/ouster-ros
- Generates a pointcloud 
- Will need to convert this pointcloud to a laser scan output for the path planning algo

# IMU(inertia measurement unit)
https://www.sbg-systems.com/wp-content/uploads/Ellipse_Series_Leaflet.pdf
This is our inertial measurement unit, these are the primary uses and features:
It has 3 primary hardware components that make up the imu. 3 Axis Gyroscopes, 3 Axis Magnetometers, 3 Axis Accelerometers.
* Accelerometers read the acceleration it is currently moving at
* The gyroscopes is used to measure the angle at which the system is currently at
* Magnetometers measures the forces currently acting on it.

The IMU model being used is the Ellispe-N:

![image](https://github.com/SEG4910-Capstone/Autonomous-Snowplow-Capstone/assets/71093667/70ebf2ff-2cda-4332-9d06-2bd1b6916526)

![image](https://github.com/SEG4910-Capstone/Autonomous-Snowplow-Capstone/assets/71093667/2215e042-b356-46fa-968e-07e0134cb913)


The drivers we are using for the system can be found here:
https://github.com/SBG-Systems/sbg_ros2_driver


# MOTORS
![image](https://github.com/SEG4910-Capstone/Autonomous-Snowplow-Capstone/assets/67022316/837f4df0-908f-4d03-bbfa-321336fcd68e)
![image](https://github.com/SEG4910-Capstone/Autonomous-Snowplow-Capstone/assets/67022316/677a97bd-93a3-4ae1-88e7-a55754a53419)
Motor operates at 24VDC with no builtin encoders. There are four wires coming out from the motor where two are for VCC, GND, and two other wires for brake control. The brake operates using a electromagnetic mechanism, thus the wires for controlling the physical brakes. In our case, the brakes will not be incorporated in the software control. 

# MOTOR CONTROLLER

# MIRCRO CONTROLLERS(ESP32)





