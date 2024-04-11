# Welcome to the Autonomous-Snowplow-Capstone wiki!

# Outline
This capstone will be working towards an autonomous snowplow vehicle being developed by the UOttawa Autonomous Vehicle Team. It mainly focuses on the autonomy aspects of the vehicle with some involvement in the software/hardware communication interface through drivers. Additionally, involvement with electrical components may be required as the developed drivers are tested. Some aspects of software development relating to autonomy include: object detection, localization and mapping, path planning, and behaviour trees. To accomplish autonomous capabilities, Robot Operating System (ROS) will be used to collect information from sensors, run simulations, and eventually, drive the vehicle.  
<br/>
As this is a large system that depends on not just software, but electrical and mechanical components, the full completion of vehicle autonomy may not depend solely on the success of this capstone project. The members of this capstone will work closely with the club and it's members to implement, and adapt to evolving requirements or problems that may arise as the various system components come together. 
 
<br/>
<br/>

# Team members current and future roles
| Name | Email | Stu. No. | Role |
|----------|----------|----------|----------|
| Sam | sokak074@uottawa.ca| 300200869 | Software Developer |
| Mohanad | mmoha323@uottawa.ca | 300195077 | Systems Developer |
| Deb | ioyet006@uottawa.ca | 300174001 | Systems Developer |
| Joon | slee305@uottawa.ca | 300184520 | Project Manager |
| Harieshan | helam038@uottawa.ca | 300196433 | Controls Developer |
| Azan | amuba053@uottawa.ca | 300175847 | Software Developer |

<br/>
<br/>

# Objectives (Benefit to customer, key things to accomplish, criteria for success)

**Benefit to Customer:**
<br>
- _Enhanced Efficiency:_
  - Automate snow removal process, reducing manual effort and time.
  - Ensure timely and efficient clearing of snow-covered areas.
- _Improved Safety:_
  - Minimize risks associated with manual snowplow operation.
  - Implement advanced object detection and avoidance mechanisms.
  - Enhance overall safety for pedestrians and property.

**Key Things to Accomplish:**
<br>

**Autonomy Related Projects:**
- _Object Detection/Classification + Behaviour Tree:_
  - Develop robust object detection and classification algorithms.
  - Implement effective behaviour trees for decision-making.
  - Ensure accurate identification and response to obstacles.
- _Sensor Integration:_
  - Integrate sensor data seamlessly into the ROS framework.
  - Create a virtual environment reflecting real-world conditions.
  - Ensure reliability and accuracy of sensor readings.
- _Goal Setting & Path Planning:_
  - Develop algorithms for dynamic path planning.
  - Enable the snowplow to navigate efficiently around obstacles.
  - Implement reliable goal-setting mechanisms for destination selection.

**Software <-> Hardware Projects:**
- _Wheel Controller:_
  - Design and implement a robust driver for wheel control.
  - Ensure smooth translation of commands from the software to hardware.
  - Guarantee precise movement and control of the snowplow.


**Criteria for Success:**
- _Functionality:_
  - The autonomous snowplow should effectively detect and navigate around obstacles.
  - Object detection and classification algorithms should reliably identify various objects.
  - Path planning algorithms should successfully guide the snowplow to its destination.
- _Reliability:_
  - The system should operate reliably under various environmental conditions.
  - Sensor integration should provide accurate and consistent data.
  - Wheel control mechanisms should function smoothly without errors or malfunctions.
- _Safety:_
  - The snowplow should prioritize safety by avoiding collisions and hazards.
  - Object detection and avoidance algorithms should respond promptly to obstacles.
- _Usability:_
  - The user interface should be intuitive and easy to use.
  - Operators should be able to set goals and monitor the snowplow's progress efficiently.
  - Maintenance and troubleshooting procedures should be well-documented and accessible.
- _Performance:_
  - The autonomous snowplow should demonstrate efficient snow removal capabilities.
  - Path planning algorithms should optimize routes for time and energy efficiency.
<br/>
<br/>

# Expected architecture
The following diagram presents the physical layout of the autonomous snowplow system. The Jetson Xavier runs ROS and is responsible for taking in external sensor information, and outputting signals to the motor controller which will drive the two motors. Additionally, the E-Stop will kill power to the motor controllers thus killing the motors in case of an emergency. <br/>
![image](https://github.com/SEG4910-Capstone/Autonomous-Snowplow-Capstone/assets/67022316/df252b7c-86a2-469a-bee8-6b857032838c)

The following diagram defines the high level architecture of the ROS stack. The _"Transformations"_ define the vehicle's physical dimensions and boundaries. The _"Sensors + Odometry"_ will then take the external input from the sensors defined previously and output information that is comprehensible for localization and mapping. _Simultaneous Localization and Mapping (SLAM)_ will generate a virtual environment of the robot using the information from the _"Transformations"_ and the _"Sensors + Odometry"_ to map its surroundings and localize itself within that map. The _"Path Planner & Controller"_ will use that virtual environment to run the path planning algorithm and send out commands to the motor controller. In addition, the _"Behaviour Tree"_ will monitor the current environment and adjust how the robot will behave based on certain conditions. This could be anything from what actions to take after something comes within 10cm of its proximity, no movement after sending control commands for 10 seconds, etc. <br/>
![image](https://github.com/SEG4910-Capstone/Autonomous-Snowplow-Capstone/assets/67022316/87dd4f0c-d6ec-4663-8979-3e7773f93ffe)

<br/>
<br/>

# Anticipated risks (engineering challenges)
### 1. **Environmental Variability:**
   - There are many different types of snow conditions (wet, dry, icy, etc) which all need to be accounted for as it affects the effciency of the snow plow and how it operates.
   - Extreme weather conditions (heavy snowfall, freezing rain, strong winds, sub-zero temperatures, etc) could affect the accuracy of the sensor and may damage the physical build of the snow plow, which means we need to ensure that our model is strong enough to withstand it.

### 2. **Object Detection and Classification Difficulties:**
   - The software engineering aspect will be comeplex as we will be developing algorithms that are capable of differentiating between static and moving obstacles, possibly in the midst of heavy snow weather.
   - Introduces an extensive amount of variables that need to be accounted for when conducting testing for the product.

### 3. **Software and Hardware Integration:**
   - There will be challenges in integrating software algorithms with physical hardware components as our team has limited expertise in hardware/real-time systems.

### 4. **Algorithmic Efficiency:**
   - We will also need to be developing efficient algorithms that would map out the route to plow, which is optimized to complete its task in the shortest amount of time.
   - This algorithm alone will require extensive testing to ensure it's following the expected route, and is able to follow the computations in inclement weather.

### 5. **Safety and Collision Avoidance Systems:**
   - We will also need to account for for unexpected scenarios, like pedestrian interference or unforeseen obstacles, which means we will need to implement some form of fail-safe mechanism to ensure everyone's safety.

### 6. **Power Management and Energy Efficiency:**
   - We need to ensure the snowplow has sufficient power for extended use, especially in severe weather conditions.
   - Balancing the distribution of energy use between mobility, sensor operations, and computing demands.

### 7. **Regulatory and Compliance Issues:**
    - We need to ensure that we are adhering to regulations related to autonomous vehicles and public safety.
    - Ensuring the system meets all required certifications and safety standards.

### 8. **Testing and Validation:**
    - Conducting comprehensive testing in real-world scenarios to validate the functionality and reliability of the system will be difficult considering the wide range of situtations the snow plow can be used in.
    - Developing a rigorous quality assurance process to identify and fix issues before deployment will be difficult as it will need to be integrated with the hardware as well.

<br/>
<br/>



# Legal and social issues
It is important to consider and address legal and social issues of technology projects, and this is especially true in our case as the field of autonomous vehicles is relatively modern and controversial.

**Legal Issues:**
- _Liability and Responsibility:_
  - Determining who is legally responsible in case of accidents or damage caused by the autonomous snowplow.
  - This may include establishing liability agreements with all stakeholders involved, including our team (software developers), hardware manufacturers, users, uOttawa Autonomous Vehicle Team, etc.
- _Regulatory Compliance:_
  - Ensuring compliance with existing transportation and road safety regulations. This is crucial for an autonomous vehicle project such as this one. 
  - Moreover, understanding and adhering to specific regulations governing autonomous vehicles, if any, in the project's operating region.
- _Privacy Concerns:_
  - Addressing potential privacy issues, especially if the snowplow uses sensors that may inadvertently capture private property or individuals.
- _Data Security:_
  - Implementing robust security measures to protect sensitive data collected by the snowplow's sensors.
  - Complying with data protection laws and regulations to safeguard user information.

**Social Issues:**
- _Job Displacement:_
  - Consider and discuss the potential impact of the autonomous snowplow project on traditional snow removal jobs due to increased automation. Explore ways to minimize negative consequences.
- _Public Perception and Acceptance:_
  - Assessing public acceptance of autonomous snowplows and addressing any concerns or fears. This can be done by establishing a simple feedback loop with the local community to understand their views on autonomous snowplows.
- _Accessibility and Inclusivity:_
  - Consider how the autonomous snowplow project can be designed to benefit a wide range of users and avoid unintentional biases(e.g., algorithm biases against certain groups).
- _Sustainability Awareness:_
  - Be mindful of the project's environmental impact and look for small-scale sustainable practices in hardware development, if applicable. 
- _Ethical Considerations and Decision-Making:_ 
  - Avoiding discriminatory practices, and considering the societal impact of the technology beyond immediate project goals.
  - Ensuring that the development and deployment of the autonomous snowplow adhere to ethical standards by discussing potential ethical dilemmas and how the team plans to address them.
<br/>
<br/>

# Initial plans for first release.
**Based on the software activities required for building the autonomous snowplow, the following activities are feasible for completion at the end of the first semester :** <br/>
* Object detection/classification + Behavior tree: <br />
  * The team shall utilize machine learning to identify objects. Using the information from the machine learning model, when an object is identified or multiple objects are identified, we shall use a behavior tree to decide what actions are performed in those different situations.<br/>
* Sensor Integration 
  * Programs that read the information provided by sensors built with the snowplow shall be implemented.<br/>
* Wheel controller
  * The program required to control the motors for the wheels shall be implemented by the end of the semester<br/>
<br/>

**The following is anticipated to be done in the second release:**
* Plow controller
* snow plow goal setting & path planning 
</br>
</br>
