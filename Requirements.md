# User Requirements

## Requirements Table 

| Priority        |    Requirement |            Type | Benefits |
|:-----------------|:-----------------|:-----------------|:-----------------|
|1 |The system shall integrate vairous omponents to ultimatley automate the snow removal proces. | FR | This high-level functional requirement aims to enhance efficiency by decreasing labor and time costs associated with manual snow removal.     |
| | The system must implement advanced object detection and avoidance mechanisms.    | FR    |  This requirement is necessary to ensure the mitigation of collisions and property damage.   |
|     | The system must integrate sensor data seamlessly into the ROS framework.    | FR   |This provides real-time environmental awareness which is essential for the snowplow's performance.|
| | The system must implement a robust driver for wheel control.    | FR    | Having a robust driver |
| | The path planning algorithms must successfully guide the snowplow to its destination 90% of the time   | FR    |
| | The autonomous snow plow must operate reliably under various environmental conditions.    | FR    |
| | The sensor integration component of the system must provide accurate and consistent data 85% of the time.   | FR    |
| | The autonomous snowplow operators must be able to set goals and monitor the snowplow's progress efficiently| FR    |
| | The system should implement real-time monitoring and reporting capabilities to detect and address issues.   | NFR    |
| | The autonomous snowplow must navigate efficiently around obstacles.    | FR    |
|| The wheel controler shall ensure translations of commands from the software to hardware with a 95% accuracy rate.     | FR    |
| | The user interface should be intuitive and easy to use.   | FR    |
||The wheel control mechanisms must function smoothly without errors or malfunctions. |NFR |

## Filtering/Cleaning Strategy
## Prioritization Strategy


**Benefit to Customer:**
<br>
1. - _Enhanced Efficiency:_
1.   - Automate snow removal process, reducing manual effort and time.
1.   - Ensure timely and efficient clearing of snow-covered areas.
1. - _Improved Safety:_
1.   - Minimize risks associated with manual snowplow operation.
1.   - Implement advanced object detection and avoidance mechanisms.
1.   - Enhance overall safety for pedestrians and property.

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