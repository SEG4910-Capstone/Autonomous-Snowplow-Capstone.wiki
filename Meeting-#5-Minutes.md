Sept 21, 2024

# Discussion Topics:
- Planned timeline
- Objectives to hit by the end of the semester
- Components to test and complete

## Planned Timeline
- Mechanical team expects to be finished with their work around early Oct which will allow the electrical team to come in and place the components required for integration testing. The official integration testing timeline is expected to be Nov 3rd
- We (the capstone team) will work with the electrical team to verify and test the different components of the snowplow.

## Objectives to hit by the end of the semester
- Be able to drive the robot using the controller
- Have autonomous waypoint navigation with reasonable accuracy. The reasonable accuracy is not defined yet but looking at around under 10-20cm accuracy between the software projected location of the vehicle and the actual robot. 
- Implement RTK GPS (Optional based on how testing goes).
- Integrate all the sensor information using UKF filter to generate a stable and accurate odometry information
- Create a keep-out zone that the robot must not go out of
- Create good documentation for the future club team to follow along.
## Components to test and complete
- Complete the motor controller driver with encoder input
> The encoder is now available and we have tested the functionality with the HDC2460 motor controller. Now, the driver needs to take in the information from the encoder to produce the position and velocity state of the wheel. This will be used in ros2_control to generate the robot's odometry which will be fused later on with the IMU and GPS to get a more accurate reading of the robots position.
- Test remote control driver with ros2_control to drive the virtual robot 
> If the virtual control works, the physical control in theory should work assuming the motor controller driver is properly implemented. The virtual simulation takes in the same command input of /cmd_vel as the physical driver does.
- Test the sensor fusion and autonomous driving functionality 
> Once all the code relating to driving the robot is completed and tested, mount all the sensors and start the autonomous waypoint following program. Measure the precision, accuracy, and safety of this software.