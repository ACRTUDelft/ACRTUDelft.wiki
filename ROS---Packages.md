# ROS - Packages #
The ros nodes for this project are all part of a package containing other nodes with similar uses. The packages in the project and the nodes/messages that they contain are listed below.  

## acr_debug ##
A package containing nodes that are usefull while debugging the behaviour of the robot, but will not be used in the final product. This package contains nodes for monitoring the state of sensors and the modules, simulating sensor input and moving the turtle.
- [WiFiControls] (../wiki/node-WiFiControls)  
  A node that lets the [ACRRCApp] (../wiki/app---main) connect to the robot
- [turtleBridge] (../wiki/node-turtleBridge)  
  A node that relais messages on `cmd_vel` to `turtle1/cmd_vel`
- [keyboard_sensors] (../wiki/node-keyboard_sensors)  
  A node for simulating sensor input using the keyboard
- [module_display] (../wiki/node-module_display)  
  A node that displays the current state of all modules
- [ultrasonic_display] (../wiki/node-ultrasonic_display)  
  A node that displays the measurements of all ultrasonic sensors
- [battery_display] (../wiki/node-battery_display)  
  A node that displays the battery charge

This package also includes the following launch profiles:
- `display.launch`  
  Launches all display nodes from this package
- `turtle.launch`  
  Launches the turtle node and the turtleBridge

## acr_hardware ##
A package containing all the nodes that directly communicat with the hardware. Any node outside this package should never use the wiringpi library.
- [moduleControl] (../wiki/node-moduleControl)  
  A node that interfaces the modules
- [ultrasonicSensors] (../wiki/node-ultrasonicSensors)  
  A node that sends the distances measured by all ultrasonic sensors
- [flirLepton] (../wiki/node-flirLepton)  
  A node that reads the image data from the flir lepton
- [engineControl] (../wiki/node-engineControl)  
  A node that drives the engines from Geometry/Twist messages

## acr_core ##
A package containing all the nodes that create the behaviour of the robot.
- [core] (../wiki/node-core)  
  A node for the main behaviour (the state machine) of the robot
- [cameraToAngle] (../wiki/node-cameraToAngle)  
  A node that performs the image detection

## acr_udometer ##
A package containing a node that can be used for rain forecasting.
- [udometer] (../wiki/node-udometer)  
  A node that used the Buienradar API to predict the weather
- [Udometer.msg] (../wiki/msg-acr_udometer-udometer)  
  A message used for sending the gathered weather data

## acr_msgs ##
A package containing messages that are used by the robot.
- [Ultrasonic.msg] (../wiki/msg-acr_msgs-ultrasonic)  
  A message used for sending ultrasonic sensor data
- [ModuleState.msg] (../wiki/msg-acr_msgs-modulestate)  
  A message used for sending module states