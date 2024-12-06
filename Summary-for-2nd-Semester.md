# Capstone Summary

## Member Contribution Table

| Team Member   | Contributions | Estimated Time Spent |
| ------------- | ------------- | -------------------- |
| Azan  | <ul><li>Collaborated on the design, development and implementation of the revamped uOAV club website</li><li>Worked on testing and verifying website functionality, and fixing bugs or visual issues to enhance user experience</li><li>Assisted in project documentation and management</li></ul>  | ~ 80-90 hrs  |
| Deb  | <ul><li>Collaborated on the design, development and implementation of the revamped uOAV club website</li> <li>Assisted with website testing and bug fixing</li><li>Assisted in business analysis documentation and meeting management</li></ul>  | ~ 70-80hrs  |
| Harieshan | <ul><li>Implemented close loop feedback for accurate wheel movement for motor control</li><li>Assisted with integration testing between motor control and other software components</li><li>Assisted in project documentation and management</li> </ul>| ~ 80-90 hrs  |
| Joon | <ul><li>Continued implementing and debugging Nav2 functionalities (Path planning, BT, SLAM)</li><li>Worked on migrating simulation environment due compatibility issues with hardware</li><li>Worked on integration testing between various software and hardware components</li><li>Assisted with project documentation and issue tracking</li><li>Researched and held tutorial session for ROS development</li></ul>  | ~ 100-120 hrs  |
| Mohanad | <ul><li>Fully integrated and tested Xbox Remote Control with robot simulation and with physical motor control</li><li>Assisted with simulation debugging and collaborated on the development of certain navigation components</li><li>Worked on testing and verifying the revamped club website</li><li>Assisted with project documentation and issue tracking</li></ul> | ~ 80-90 hrs  |
| Sam | <ul><li> Continued working on and debugging virtual simulation testing</li> <li>Collaborated on the migration of the simulation environment and the integration between software-hardware components</li> <li>Assisted with project documentation and issue tracking</li></ul>| ~ 80-90 hrs  |

## Work Completed to Date

Our team has made significant progress across multiple aspects of the autonomous snowplow project, achieving key milestones in software development, hardware integration, and project deliverables:
### Main Software Component Milestones
* **Motor Control:** 
  * Developed and tested the motor control system, including a ROS2-based driver and hardware interface, with closed-loop feedback to ensure accurate wheel movement.
* **Remote Control:** 
  * Configured and verified the Xbox controller for manual vehicle operation, successfully mapping inputs to ROS2 command signals (cmd_vel).
* **Autonomous Navigation:** 
  * Enhanced the path-planning algorithm and integrated an RTK GPS solution for precise navigation.
* **Simulation:** 
  * Migrated to a new simulation platform due to deprecation, ensuring continued functionality and compatibility with project goals.
* **Website Revamp:** 
  * Successfully rebranded and deployed the uOAV Club website at https://www.uocav.ca/, providing an updated and professional online presence.
### Other Milestones
* **Testing and Verification**:
  * Conducted rigorous testing for individual components, including simulation-based movement, hardware communication, website testing, and integration tests for combined functionality.
* **Hardware-Software Integration:**
  * Integrated software components with physical hardware, ensuring seamless communication and operation of the autonomous snowplow.
* **Collaboration and Knowledge Transfer:**
  * Worked closely within our team and alongside the uOAV Club team throughout the project, ensuring knowledge transfer via tutorials, collaborative work sessions, and extensive documentation on the project's Wiki.

## Challenges encountered and resolved

Throughout the development of the autonomous snowplow project, our team faced several technical and logistical challenges. These challenges spanned the software, hardware, and integration domains, providing valuable learning experiences. Below is a summary of the challenges and how they were addressed:
### 1. Initial Setup and Tool Familiarization
* _<ins>Challenge:</ins>_ Setting up development environments, especially on macOS systems, and learning to use new technologies like ROS2 presented a steep learning curve in the project’s early stages.
* _<ins>Resolution:</ins>_ With collaborative troubleshooting and knowledge sharing, we streamlined the environment setup and gained proficiency in the required tools and technologies.

### 2. Portability and Compatibility Issues
* _<ins>Challenge:</ins>_ When transferring the ROS2 simulation code from a Windows environment to the Jetson Orin (an ARM64 platform), the code became unstable due to incompatible and/or deprecated plugins and software platforms.
* _<ins>Resolution:</ins>_ We identified the incompatible plugins and platforms and migrated the simulation environment to use alternatives that were compatible with ARM64, ensuring the simulation environment functioned as intended on the Jetson device.

### 3. Hardware Dependencies and Integration
* _<ins>Challenge:</ins>_ As this project is part of a large system that depends on not just software, the full integration testing of the physical snowplow was not feasible within the timeline of our capstone. This is due to our team and the club facing hardware delays, which was a known risk from the beginning of this capstone project.   
* _<ins>Resolution:</ins>_ To mitigate this, we continuously tested individual hardware units and conducted extensive testing in a simulated environment to ensure system readiness for future physical testing. The goal has been to ensure seamless integration between the components and the full physical system once it is ready for testing.

### Wiki Documents
Project Architecture
<br/>
https://github.com/SEG4910-Capstone/Autonomous-Snowplow-Capstone/wiki/Architecture
<br/>

Main Software Components
<br/>
https://github.com/SEG4910-Capstone/Autonomous-Snowplow-Capstone/wiki/Main-Software-Components
<br/>

Website Development
<br/>
https://github.com/SEG4910-Capstone/Autonomous-Snowplow-Capstone/wiki/Website-Development-Documentation
<br/>

Project Requirements
<br/>
https://github.com/SEG4910-Capstone/Autonomous-Snowplow-Capstone/wiki/Requirements
<br/>

Deployment and Handover Plans
<br/>
https://github.com/SEG4910-Capstone/Autonomous-Snowplow-Capstone/wiki/Deployment-and-Handover-Plans
<br/>

Final Achievements and Lessons Learned
<br/>
https://github.com/SEG4910-Capstone/Autonomous-Snowplow-Capstone/wiki/Final-Achievements-and-Lessons-Learned
<br/>

Summary for 1st Semester
<br/>
https://github.com/SEG4910-Capstone/Autonomous-Snowplow-Capstone/wiki/Summary-for-1st-Semester
<br/>

Meeting Note Links
<br/>
_<ins>1st Semester:</ins>_
<br/>
Meeting 1 - https://github.com/SEG4910-Capstone/Autonomous-Snowplow-Capstone/wiki/Meeting-%231-Minutes
<br/>
Meeting 2 - https://github.com/SEG4910-Capstone/Autonomous-Snowplow-Capstone/wiki/Meeting-%232-Minutes
<br/>
Meeting 3 - https://github.com/SEG4910-Capstone/Autonomous-Snowplow-Capstone/wiki/Meeting-%233-Minutes
<br/>
Meeting 4 - https://github.com/SEG4910-Capstone/Autonomous-Snowplow-Capstone/wiki/Meeting-%234-Minutes
<br/>
_<ins>2nd Semester:</ins>_
<br/>
Meeting 5 -https://github.com/SEG4910-Capstone/Autonomous-Snowplow-Capstone/wiki/Meeting-%235-Minutes-%E2%80%90-2nd-Semester
<br/>
Meeting 6 - https://github.com/SEG4910-Capstone/Autonomous-Snowplow-Capstone/wiki/Meeting-%236-Minutes
<br/>

LIDAR Documents
<br/>
https://ouster.com/products/hardware/os0-lidar-sensor
<br/>
https://github.com/ouster-lidar/ouster-ros

IMU Documents
<br/>
https://www.sbg-systems.com/wp-content/uploads/Ellipse_Series_Leaflet.pdf 

Motor Controller Documents
<br/>
https://www.roboteq.com/docman-list/motor-controllers-documents-and-files/documentation/user-manual/272-roboteq-controllers-user-manual-v21/file
<br/>
https://www.roboteq.com/docman-list/motor-controllers-documents-and-files/documentation/datasheets/hdc24xx-datasheet/847-hdc24xx-datasheet-1/file
<br/>
https://www.roboteq.com/microbasic-reference
<br/>
https://github.com/ros-controls/ros2_control_demos/tree/humble/example_2
<br/>
https://github.com/joshnewans/diffdrive_arduino/tree/humble

Micro Controller Documents
<br/>
https://github.com/amaork/libi2c
<br/>

### Link to Presentation Slides
* [QA Presentation Slides](https://docs.google.com/presentation/d/16A8JkafeccQxYeeMzYlDFbG90tlvFzMcbBCCiJnz_vo/edit?usp=sharing)
* [Final Presentation Slides](https://docs.google.com/presentation/d/1j21cO0XGJ_2XEZeV6Xa07Qq4olFi9_S-/edit?usp=sharing&ouid=112400382204610215549&rtpof=true&sd=true)
</br>

### Relevant Github Links
Github Issues Page (including issues for all software components): 
<br/>
https://github.com/SEG4910-Capstone/ros-workspace/issues?q=is%3Aissue
<br/>

Motor controller GitHub link: 
<br/>
https://github.com/SEG4910-Capstone/motor-controller 
<br/>

Xbox remote control Github link: 
<br/>
https://github.com/SEG4910-Capstone/xbox_remote_control 
<br/>

Simulation GitHub link:
<br/>
https://github.com/SEG4910-Capstone/ros-workspace/tree/main/src/snowplow 
<br/>

ouster ros driver Github link:
<br/>
https://github.com/ouster-lidar/ouster-ros/tree/3f9790713efb56099a7348aec6bdefa3e6807279
<br/>

Sbg systems GitHub link:
<br/>
https://github.com/SBG-Systems/sbg_ros2_driver/tree/aa63b9a189a45e0000776049e6726241a65e23c3
<br/>

Website GitHub link:
<br/>
https://github.com/SEG4910-Capstone/website
<br/>

## Updates From Original Proposal
Our project has closely adhered to the goals and scope outlined in the original proposal. We successfully accomplished all the objectives we set out to achieve, including the development and integration of various software components for the autonomous snowplow vehicle.

### Key Achievements from Proposal
* _<ins>Focus on Autonomy:</ins>_ Developed software components for object detection, localization, mapping, path planning, and behavior trees, leveraging ROS2 to enable the vehicle's autonomous capabilities.
* _<ins>Software-Hardware Communication:</ins>_ Designed and implemented robust drivers to facilitate seamless communication between the software and hardware components.
* _<ins>Remote Control Implementation:</ins>_ Configured an Xbox controller to manually operate the vehicle by translating input signals into command signals (cmd_vel) for the ROS2 control interface, validated through simulation and physical testing with motor control.
* _<ins>Revampled uOAV Club Website:</ins>_ Successfully redesigned and deployed the uOAV Club website to enhance the team’s online presence and improve usability. This task was not part of the initial proposal but was added during the second semester and completed as part of our extended contributions. 
* _<ins>Collaboration with the uOAV Team:</ins>_ Worked closely with the UOttawa Autonomous Vehicle Team to adapt to evolving requirements and ensure alignment with the larger system goals.


While we have achieved all our proposed objectives, one aspect remains pending: full integration testing with the physical snowplow system.
* As noted in the original proposal, this limitation arises due to hardware dependencies and the parallel development of electrical and mechanical components by the uOAV team.
* To address this, we focused on thorough testing of individual hardware units and software components in a simulated environment, ensuring their readiness for eventual integration.

### Final Assessment
The project has met or exceeded the expectations set in the original proposal, achieving significant milestones in autonomy, hardware-software integration, remote control implementation, and collaboration. Additionally, we successfully delivered a rebranded website, further supporting the uOAV team’s outreach efforts. Any outstanding testing is consistent with the scope and disclaimers initially outlined.
