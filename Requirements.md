# Requirements

## Prioritization Strategy
The system requirements are prioritized heavily on their impact to the system and their level of necessity. Whether these are critical components of the system or functions, the requirements labeled at Priority Level 1 absolutely must be implemented into the system. If a Level 1 requirement is not included in the system, it either would not run or would not include necessary functions in the autonomous snowplow. In Priority Level 2 requirements are also important, similar to those in Level 1, and should be included in the implementation as they work logically into the system. The system would still run without these, although it would make the system significantly worse. Priority Level 3 requirements should also be in the system, but are not necessary for the system to run. These are mainly quality of life components and things you would expect to see in high quality systems. Finally, Priority Level 4 requirements are not needed in the system, and are there in order to make the system run nicer, or for convenience. These should only be included if there is extra time. 

## Requirements Table 

| Priority        |    Requirement |            Type | Benefits |
|:-----------------|:-----------------|:-----------------|:-----------------|
|1 |The system shall integrate vairous omponents to ultimatley automate the snow removal proces. | FR | This high-level functional requirement aims to enhance efficiency by decreasing labor and time costs associated with manual snow removal.     |
| | The system must implement advanced object detection and avoidance mechanisms.    | FR    |  This requirement is necessary to ensure the mitigation of collisions and property damage.   |
| | The system must integrate sensor data seamlessly into the ROS framework.    | FR   |This provides real-time environmental awareness which is essential for the snowplow's performance.|
| | The system must implement a robust driver for wheel control.    | FR    | Having a robust driver ensures precise control and maneuverability. |
| | The path planning algorithms must successfully guide the snowplow to its destination 90% of the time   | FR | This 
| | The autonomous snow plow must operate reliably under various environmental conditions.    | FR    |
| | The sensor integration component of the system must provide accurate and consistent data 85% of the time.   | FR    |
| | The autonomous snowplow operators must be able to set goals and monitor the snowplow's progress efficiently| FR    |
| | The system should implement real-time monitoring and reporting capabilities to detect and address issues.   | NFR    |
| | The autonomous snowplow must navigate efficiently around obstacles.    | FR    |
|| The wheel controler shall ensure translations of commands from the software to hardware with a 95% accuracy rate.     | FR    |
| | The user interface should be intuitive and easy to use.   | FR    |
||The wheel control mechanisms must function smoothly without errors or malfunctions. |NFR |

## Filtering/Cleaning Strategy



