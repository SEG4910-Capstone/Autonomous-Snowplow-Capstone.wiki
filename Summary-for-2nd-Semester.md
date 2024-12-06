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

Meeting Note Links
<br/>
Meeting 1 - https://github.com/SEG4910-Capstone/Autonomous-Snowplow-Capstone/wiki/Meeting-%231-Minutes
<br/>
Meeting 2 -https://github.com/SEG4910-Capstone/Autonomous-Snowplow-Capstone/wiki/Meeting-%232-Minutes
<br/>
Meeting 3 -https://github.com/SEG4910-Capstone/Autonomous-Snowplow-Capstone/wiki/Meeting-%233-Minutes
<br/>
Meeting 4 -https://github.com/SEG4910-Capstone/Autonomous-Snowplow-Capstone/wiki/Meeting-%234-Minutes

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
</br>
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

### Have you achieved what you planned for the first semester?
<br/> 

We were able to achieve the majority of the tasks that we had planned to accomplish for this first semester. Most of our members had a very limited understanding of the tech stack required for this project, such as using ROS/NAV2, and as anticipated, we spent the first few weeks of the semester reading through various documentation and completing different tutorials. 
<br/> 
After we had developed an appropriate knowledge base, we were able to proceed and complete most of the tasks we had outlined at the beginning of the semester, such as creating a driver to act as a hardware interface for the motor controller, that is able to translate commands inputted to a computer into a serial format that the motor can understand. This semester we have also created simulations that are able to detect objects with decision trees, as well as handled reading inputs from an Xbox controller that can be used to control the snowplow.

### What is your plan for the handoff?
<br/> 
Now that we have developed several of the components independently, our main focus for next semester is to bring everything we have developed together, into one single refined product. Our client had also requested that we update their club website, which will be an additional task that we will undertake for the next semester.