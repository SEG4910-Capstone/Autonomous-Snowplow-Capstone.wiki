
The **HDC2460** is a specialized motor control device that emphasizes robust serial communication capabilities. It supports advanced motor control functions, including **PID control** for precise speed and position regulation. The device is also equipped to interface with **quadrature encoders**, enabling accurate measurement of motor position and velocity. These features make it well-suited for applications requiring high precision, such as robotics and automation systems
# HDC2460 Serial Communication

This is a C++ driver to communicate from a device (Laptop/Xavier) with the HDC2460. All the serial communication details are abstracted away in the *hdc2460_comms.hpp*. The driver is created with the intention of enabling users to call high-level functions that utilize serial communication to perform tasks such as **sending commands to drive motors** and **reading encoder values**. 

Note that the default watchdog timeout is 1 second, so certain commands should be called periodically, such as motor movement for fluid motion. 

## HDC2460 Communication Class 

This class abstracts serial communication using the C++ **serialib** library. It can function independently of **ROS2_Control** by cloning this [repository](https://github.com/uOttawaCAV/HDC2460-Serial-Communication/), making it ideal for standalone use, such as testing purposes.

### Methods
 
- *writeRead*
This function allows users to send data to the port specified by the user. It will return any response, or return "Error" if no data was before the specified timeout. 

- *setMotor1Speed* and *setMotor2Speed*
These functions allow users to specify a speed for the motors. Further details on the serial command itself (!G) is provided by Roboteq manual. Reading the manual is heavily recommended as !G can deliver different results depending on the robot's configuration/

- *readEncoders*
Functions allows user to read encoder count. Details on the serial command "?C" is provided in the Roboteq manual. Other commands are also available to get different outputs from the encoder, such as in RPM or relative count.

---

## Usage

Build the program. This generates an executable called program in the bin folder based off of **main.cpp**. *main.cpp* is used to test serial commands so serial port and serial command must be given. If a serial port is not given, it will attempt to connect /dev/ttyACM0 by default. If a serial command is not given, "?FS" will be called by default, which read a status variable in the HDC2460.  

### Build

```
git clone git@github.com:uOttawaCAV/HDC2460-Serial-Communication.git
cd HDC2460-Serial-Communication/
```

If not already present ensure directory is created.

```
mkdir build
```

Afterwards, change directory to build and build the project.
```
cd build
cmake ..
make 
```

Ensure /dev/ttyACM0 has proper permissions. 
```
sudo chmod /dev/ttyACM0
```

Or add user to dialout group to avoid running the command above everytime the usb is connected. 
```
sudo adduser $(whoami) dialout
```

### Run

Run the program with a specified port and command. 
```
./bin/program "/dev/ttyACM0" "!G 1 500"
```

Run the program with a specified command and default port /dev/ttyACM0.
```
./bin/program "!G 1 500"
```

Run the program with default command FS and default port /dev/ttyACM0. 
```
./bin/program
```

### Demo

The command `!G 1 500` is being sent in this demo. This command causes the motor assosiated with channel 1 to start running. 

https://github.com/uOttawaCAV/HDC2460-Serial-Communication/assets/25258108/ca2b6acc-4efe-45ee-a209-7dc7a66aadf0


# ROS2_Control

**ROS2_Control** is a framework within the ROS 2 ecosystem designed to manage and control hardware interfaces in robotic systems. It abstracts hardware details to enable seamless integration of various components with robotic applications. In our use case, we use ROS2_Control to simplify the HDC2460's serial communication, providing a standardized set of methods that can be easily utilized by the rest of the ROS 2 software stack. The framework can be broken into several core components:

1. **Controller Manager (CM)**:  
    Manages controllers and their interfaces, granting or restricting hardware access. It executes the control loop via its `update()` method, handling data reads from hardware, updating controllers, and writing outputs to hardware.
    
2. **Resource Manager (RM)**:  
    Abstracts physical hardware and its drivers (e.g., motors, encoders) as hardware components. It handles component lifecycles, loads plugins dynamically, and manages communication via `read()` and `write()` methods.
    
3. **Controllers**:  
    Implement control theory to calculate system inputs based on errors between desired and actual values. Controllers are derived from `ControllerInterface` and exported as plugins, with lifecycles managed by `LifecycleNode`.
    
4. **User Interfaces**:  
    Users interact with ROS2_Control through services provided by the Controller Manager, accessible via the ROS 2 CLI (`ros2 control`) or direct service calls.
    
5. **Hardware Components**:  
    Represent physical devices and are categorized into:
    
    - **System**: Complex robotic hardware (e.g., multi-DOF robots).
    - **Sensor**: Devices that sense the environment (e.g., encoders).
    - **Actuator**: Simple hardware like motors or valves.  
        These components are defined in a robot’s URDF file using the `<ros2_control>` tag.

## Differential Drive (diff drive)

A **differential drive** (diff drive) is a method of robot locomotion commonly used in mobile robots. It is based on a two-wheel setup, where each wheel is independently driven by a separate motor, and a caster or slider typically supports balance. The autonomous snowplow will employ the use of diff drive to traverse the environment. 


## diffbot_system.cpp

This [file](https://github.com/SEG4910-Capstone/motor-controller/blob/main/hardware/diffbot_system.cpp) is where magic happens. 
### Exported Interfaces
The code defines and registers the following interfaces to facilitate communication between the ROS 2 control system and the hardware:
#### **State Interfaces**
These interfaces provide the current state of the hardware components to the control system:

- **Wheel Velocity (`HW_IF_VELOCITY`)**  
    Reports the current velocity of each wheel.
- **Wheel Position (`HW_IF_POSITION`)**  
    Reports the current position (encoder angle) of each wheel.

#### **Command Interfaces**
These interfaces enable the control system to send commands to the hardware:

- **Wheel Velocity (`HW_IF_VELOCITY`)**  
    Accepts target velocity commands for each wheel, allowing the control system to influence the movement of the robot.

These interfaces are essential for integrating the hardware with the broader ROS 2 ecosystem, so that the control system can report information as well as receive commands.

### Lifecycle Management
As the name indicates, this component manages the lifecycle of the control system by calling certain function when being turn off or on.

- **`on_configure`**
    - Configures the hardware:
        - Connects to the serial device (`/dev/ttyACM0`).
        - Verifies successful connection to the hardware.
- **`on_activate` and `on_deactivate`**
    - Manage the system's active state.
    - Logs activation/deactivation processes.
- **`on_cleanup`**
    - Disconnects the serial device during cleanup.
    - Prepares the system for safe shutdown.

#### Resource Manager
This component provides method for allowing the control system to receive commands, and provide information.
- **`read`**
    - Reads encoder values via the `comms_` object.
	    - `comms_` is the object that represents the serial port associated with the HDC2460
    - Calculates wheel positions and velocities:
        - Uses encoder counts to compute the angular position (`calcEncAngle`).
        - Derives velocity as the change in position over time.
    - Updates position and velocity interfaces.
- **`write`**
    - Maps desired wheel velocities (`cmd`) to motor speeds.
    - Scales the velocities to values between -500 and 500, representing the motor controller's expected input range.
    - Sends motor speed commands via `comms_` (e.g., `setMotor1Speed`, `setMotor2Speed`).

---

### 6. **Communication Object (`comms_`)**

- Handles serial communication:
    - Reads encoder values (`readEncoderCh1`, `readEncoderCh2`).
    - Sends motor speed commands (`setMotor1Speed`, `setMotor2Speed`).
    - Ensures communication stability by verifying connections and timeouts.

---

### 7. **Wheel Object (`wheel_l_`, `wheel_r_`)**

- Represents each wheel and its state:
    - **Position (`pos`)**: Tracks angular position.
    - **Velocity (`vel`)**: Tracks angular velocity.
    - **Command (`cmd`)**: Desired velocity to be applied.
    - **Encoders (`enc`)**: Raw encoder values.

---

### 8. **Macros and Plugins**

- **`PLUGINLIB_EXPORT_CLASS`**
    - Registers the `DiffBotSystemHardware` class with ROS 2's plugin system, making it discoverable as a hardware interface.

---


### Credits

serialib library
- https://github.com/imabot2/serialib?tab=readme-ov-file
