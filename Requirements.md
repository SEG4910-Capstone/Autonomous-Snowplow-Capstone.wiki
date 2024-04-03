# Requirements

## Prioritization Strategy
The system requirements are prioritized heavily on their impact to the system and their level of necessity. Whether these are critical components of the system or functions, the requirements labeled at Priority Level 1 absolutely must be implemented into the system. If a Level 1 requirement is not included in the system, it either would not run or would not include necessary functions in the autonomous snowplow. 

In Priority Level 2 requirements are also important, similar to those in Level 1, and should be included in the implementation as they work logically into the system. The system would still run without these, although it would make the system significantly worse. 

Priority Level 3 requirements should also be in the system, but are not necessary for the system to run. These are mainly quality of life components and things you would expect to see in high quality systems. 

Finally, Priority Level 4 requirements are not needed in the system, and are there in order to make the system run nicer, or for convenience. These should only be included if there is extra time. 

## Requirements Table 

| Priority        |    Requirement |            Type | Benefits |
|:-----------------|:-----------------|:-----------------|:-----------------|
|1 |The system shall integrate various software and hardware components to ultimately automate the snow removal process. | FR | This high-level functional requirement aims to enhance efficiency by decreasing labor and time costs associated with manual snow removal.     |
|1 | The system must implement advanced object detection and avoidance mechanisms.    | FR    |  This requirement is necessary to ensure the mitigation of collisions and property damage.   |
| 2 | The system must integrate sensor data seamlessly into the ROS framework.    | FR   |This provides real-time environmental awareness which is essential for the snowplow's performance.|
| 1| The system must implement a robust driver for wheel control.    | FR    | Having a robust driver ensures precise control and maneuverability. |
|2 | The path planning algorithms must successfully guide the snowplow to its destination 90% of the time   | FR | Reliable path planning ensures efficient navigation, optimizing routes for time and energy efficiency.|
|4 | The autonomous snow plow must operate reliably under various environmental conditions 85% of the time.| NFR    | Being able to reliably work under different environmental conditions is important for consistent performance and minimizes downtime.|
| 1| The sensor integration component of the system must provide accurate and consistent data 85% of the time.   | FR    | Accurate and consistent sensor data is crucial for informed decision-making and effective navigation. |
| 2| The autonomous snowplow operators must be able to set goals and monitor the snowplow's progress efficiently| NFR    | This enables them to track progress and make adjustments as needed.|
|1| The system should implement real-time monitoring and reporting capabilities to detect and address issues.   | NFR    |This is helpful for proactive detection and resolution of issues, enhancing overall reliability.|
|2| The wheel controller shall ensure translations of commands from the software to hardware with a 95% accuracy rate.     | FR    | This ensures that commands from the software are executed accurately, leading to smoother operation.|
|3| The user interface should only cause errors from the user at most 5% of the time.   | FR    | This enables operators to interact with the system seamlessly, leading to improved productivity and user satisfaction.
|3|The wheel control mechanisms must function smoothly without errors or malfunctions. |NFR | This enhances the reliability and safety of the snowplow's movement, contributing to overall system effectiveness.|
|1|The system shall allow to run test simulations of the snowplow in an artificial environment replicating possible scenarios the snowplow might be in. |NFR | This allows for testing of any changes made, and provides a simpler way to test how the machine would perform in specific situations without having to recreate the environment in real life.|
|3| The system must have mechanisms in place that will handle hardware or software failures gracefully. |NFR| This ensures that the system can continue operating even in the event of failures, which will maintain efficiency and reduce any downtime.|
|3| Battery life and power management systems must be optimized for extended operations during long snow removal tasks. | NFR | Ensures that the snowplow can operate for a sufficient duration without needing frequent recharges, increasing operational efficiency.|
|2| The snowplow must be equipped with lights and audible signals to clearly indicate its operational status and movements to nearby individuals. | FR | Ensures safety for the system and any nearby pedestrians.|
|1| The system should have localization and mapping capabilities to accurately navigate and operate in dynamic environments. |FR| Localized mapping enables precise navigation and adaptation to changing surroundings, optimizing performance and efficiency.|





