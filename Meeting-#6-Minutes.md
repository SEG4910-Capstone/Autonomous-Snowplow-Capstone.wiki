Oct 19, 2024

# Discussion Topics:
- Updates on software development and testing
- Updates on the mechanical aspects of the project 

## Software Development and Testing - Updates
### Remote control
Remote control driver integration testing with ros2 was successful. We were able to drive around the robot using ros2_control interfaces through the bluetooth remote controller. In theory, just the component with physical hardware with the motor controller driver instead of the gazebo's simulated motor driver, this should work.

### Motor controller
- The motor controller driver needs to support the encoder inputs and calculate the position and velocity because on the encoder inputs. Once the implementation of this is complete, the compiled driver must be tested be passing it in to the ros2_control controller. The success criteria for this testing is ensuring 3 things.
1. Serial communication between the jetson and the HDC2460 motor controller
2. Accurate reading of the velocity and position of the wheel
3. Motors turning moving as intended by the passed commands 

### Autonomous navigation
- The newer jetson devices does not support the simulation software (gazebo classic) as it is running on ubuntu 22.04, ROS Humble on ARM architecture. The implication of this is that our SLAM, Nav2, robot localization, and basic movement of the simulated robot will not work. Migration to the new gazebo ignition is required so this will set back some of the progress that was made last term. However, we could use the previous code as a base and work from there. Projected time to complete this is Oct 25.

## Updates on the mechanical
- Physical completion of the robot is aimed for Nov 5th but likely to be pushed back by another week or two. There are some dependencies on the electrical components as well before the robot can be driven around with our software
