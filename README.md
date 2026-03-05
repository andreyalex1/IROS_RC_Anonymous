# REMOTE ROVER CONTROL SOFTWARE

## [TEAM]-RC

Rover movement and operations during missions must be controlled by an operator, including during autonomous missions. For this purpose, Remote Rover Control Software has been developed. This software is not a subject of the open library development contract under a related program.

This is a standard Web application that requires a Web server running on the rover under ROS2 Humble control, and any modern internet browser on the operator's device. The operator's device must be connected to the rover's network. The software implements an interface for controlling rover movement and real-time video monitoring, which provides:

*   convenient movement command input,
*   visual monitoring through camera video streams,
*   stable operation even in unstable network conditions and complex terrain.

The remote control software development was based on the beta version of the [turtlebro_web](https://github.com/voltbro/turtlebro_web) package, developed by colleagues from the Institute of Mechanics of Moscow State University based on the standard ROS2 roslibjs library.

## Licensing (License)

This software is dual-licensed:

- MIT License (see [LICENSE](https://github.com/[ORGANIZATION]/[TEAM]-RC/blob/main/LICENSE))
- Russian Open License (see [GENERAL_LICENSE-RF-RC.md](https://github.com/[ORGANIZATION]/[TEAM]-RC/blob/main/GENERAL_LICENSE-RF-RC.md))

You may use this project under the terms of either license.


## Building and Running the Web Interface
```bash
# Build the package
colcon build --symlink-install --packages-select turtlebro_web

# Run the Web server via launch
ros2 launch turtlebro_web web_server.xml

# Install dependencies
rosdep install -i --from-path src --rosdistro humble -y
