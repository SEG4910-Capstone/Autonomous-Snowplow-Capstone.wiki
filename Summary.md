# Capstone Summary

## Member Contribution Table

| Team Member   | Contributions | Estimated Time Spent |
| ------------- | ------------- | -------------------- |
| Azan  | <ul><li>Assisted in developing and refining simulation environment within Rviz and Gazebo</li><li>Assisted in project documentation and management</li>  | ~ 60-70 hrs  |
| Deb  | <ul><li>Assisted in business analysis documentation and meeting management</li><li>Assisted with remote controller implementation </li>   | ~50-60hrs  |
| Harieshan | <ul><li>Developed Hardware Interface for HDC2460 Motor Controller</li><li>Assisted in project documentation and management</li> | ~ 60-70 hrs  |
| Joon | <ul><li>Implemented and tested Nav2 functionalities (Path planning, BT, SLAM)</li><li>Assisted with HDC2460 driver development</li><li>Researched and held tutorial session for ROS development</li></ul>  | ~ 60-70 hrs  |
| Mohanad | <ul><li>Implemented and tested I2C communication between xbox controller/esp32 and jetson xavier</li><li>Developed ```xbox_remote_control``` ros package for handling remote control</li><li>Assisted with project documentation and issue tracking</li></ul> | ~ 60-70 hrs  |
| Sam | <ul><li> Designed the Snowplow for virtual simulation testing </li> <li> Worked on getting precise weight & force distribution for simulation  </li> <li> Assisted in system description definition  </li> </ul>| ~ 60-70 hrs  |

### Summary of issues you have had to consider and resolve

An early issue we had was learning the new tech stack and trying to integrate the tech stack in Mac environments. We were able to resolve this by following hands-on tutorials and reading documentation. We also had to consider the best way to split up the project to ensure we could all simultaneously work on it. We had client meetings that provided insights into the best way to resolve this issue. Throughout the semester, we all encountered roadblocks and reached out to knowledgeable members of the Autonomous Vehicles Team for support. We also spent some time finding useful and relevant tutorials, libraries, and repos to assist us. 


### Wiki Documents
Project Architecture
<br/>
https://github.com/SEG4910-Capstone/Autonomous-Snowplow-Capstone/wiki/Architecture
<br/>

Main Software Components
<br/>
https://github.com/SEG4910-Capstone/Autonomous-Snowplow-Capstone/wiki/Main-Software-Components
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

### Link to presentation slides with software architectures
</br>
https://docs.google.com/presentation/d/1miLY6DKy2OKR2tDbNADWxUNL4dWr-swcTtvBpwnnocQ/edit?usp=sharing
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

### Have you achieved what you planned for the first semester?
<br/> 

We were able to achieve the majority of the tasks that we had planned to accomplish for this first semester. Most of our members had a very limited understanding of the tech stack required for this project, such as using ROS/NAV2, and as anticipated, we spent the first few weeks of the semester reading through various documentation and completing different tutorials. 
<br/> 
After we had developed an appropriate knowledge base, we were able to proceed and complete most of the tasks we had outlined at the beginning of the semester, such as creating a driver to act as a hardware interface for the motor controller, that is able to translate commands inputted to a computer into a serial format that the motor can understand. This semester we have also created simulations that are able to detect objects with decision trees, as well as handled reading inputs from an Xbox controller that can be used to control the snowplow.

### What is your plan for the second semester?
<br/> 
Now that we have developed several of the components independently, our main focus for next semester is to bring everything we have developed together, into one single refined product. Our client had also requested that we update their club website, which will be an additional task that we will undertake for the next semester.