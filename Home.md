# Welcome to the Autonomous-Snowplow-Capstone wiki!

# Outline
**The outline goes here (look at the doc in the pinned message on discord. it has a good outline to base it off. i will be using that to fill
the section on the first and second release**
<br/>
<br/>

# Team members current and future roles
| Name | Email | Stu. No. | Role |
|----------|----------|----------|----------|
| Sam | sokak074@uottawa.ca| 300200869 | Business Analyst |
| Mohanad | mmoha323@uottawa.ca | 300195077 |QA manager|
| Deb | ioyet006@uottawa.ca | 300174001 |Architect|
| Joon | slee305@uottawa.ca | 300184520 | Project Manager|
| Harieshan | helam038@uottawa.ca | 300196433 | Build Manager|
| Azan | amuba053@uottawa.ca | 300175847 |Lead Developer |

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
**Arch goes here**
<br/>
<br/>

# Anticipated risks (engineering challenges)
**Risks**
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
