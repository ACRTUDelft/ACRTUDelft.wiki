#ROS - Channels#

This page contains an overview of all the used channels, their properties and uses.
The channels are split in three categories: send, receive and proces.
Sending channels will send data to the hardware (for example to the engines), receiving channels will receive data from the hardware (for example sensor data) and processing channels will transfer processed data (for example positions of recognized people). The following list contains all the used channels divided in these three categories:

**Send**
- [sensor_module](#sensor_module)
- [cmd_vel] (#cmd_vel)

**Receive**
- [sensor_ultrasonic] (#sensor_ultrasonic)
- [sensor_battery] (#sensor_battery)
- [sensor_module](#sensor_module)
- [IR_heatmap](#IR_heatmap)
- [udometer](#udometer)

**Proces**
- [sensor_camera] (#sensor_camera)

###<a name="sensor_ultrasonic">sensor_ultrasonic</a>###
This channel will publish all data measured by the ultrasonic sensors of the robot.  
Message type: [sensor_msgs/Range]  
- `radiation_type`: The integer value of the producing sensor as defined in [constants].
- `range`: The measured range in cm.

###<a name="sensor_camera">sensor_camera</a>###
This channel will publish the processed data received by the infrared camera.  
Message type: [std_msgs/Float32]
- `data`: The angle where a person is found. This angle is negative for left, positive for right and NaN when no person is detected.

###<a name="sensor_battery">sensor_battery</a>###
This channel will publish the data received by the battery monitor.  
Message type: [std_msgs/Float32]
- `data`: The battery charge as a value between 0 (empty) and 1 (full).

###<a name="sensor_module">sensor_module</a>###
This channel is used to communicate with the modules. This is done by either sending an interaction state to them or receiving the service state from them.  
Message type: [diagnostic_msgs/KeyValue]
- `key`: The module sending/receiving the data, notated as 'module:#' where # is the decoding int for the module as specified in [constants].
- `value`: The int decoding of the state of the module as specified in [constants].

###<a name="cmd_vel">cmd_vel</a>###
The channel used to communicate with the engines.  
Message type: [geometry_msgs/Twist]
- `linear.x` = The linear (forward) speed of the robot.
- `angular.z` = The angular (turning) speed of the robot, where negative values are to the right and positive values are to the left.

###<a name="IR_heatmap">IR_heatmap</a>###
This channel will publish the images created by the Flir Lepton camera.  
Message type: [sensor_msgs/Image]  
- `height` = The height of the image in pixels.
- `width` = The width of the image in pixels.
- `encoding` = The encoding of the image (MONO8).
- `data` = The image data.

###<a name="udometer">udometer<a>###
This channel publishes when it will start/stop raining.
Message type: [geometry_msgs/Vector3]  
- `x` = Current rain in mm/h.
- `y` = Time until the weather will change.
- `z` = Rain value after the change in mm/h


[constants]: ../wiki/ros---constants

[geometry_msgs/Vector3]: http://docs.ros.org/api/geometry_msgs/html/msg/Vector3.html
[sensor_msgs/Image]: http://docs.ros.org/api/sensor_msgs/html/msg/Image.html
[geometry_msgs/Twist]: http://docs.ros.org/api/geometry_msgs/html/msg/Twist.html
[diagnostic_msgs/KeyValue]: http://docs.ros.org/jade/api/diagnostic_msgs/html/msg/KeyValue.html
[sensor_msgs/Range]: http://docs.ros.org/jade/api/sensor_msgs/html/msg/Range.html
[std_msgs/Float32]: http://docs.ros.org/jade/api/std_msgs/html/msg/Float32.html