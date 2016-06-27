# core #
|||
|---|---|
| Package | acr_core |
| Language | c++ |
| Subscribed to | - `sensor_camera`<br> - `sensor_ultrasonic`<br> - `sensor_battery`<br> - `sensor_module` |
| Publishes on | - `cmd_vel`<br> - `sensor_module`|

The core behaviour of the robot. This node will receive all sensor input and converts this to an output to the modules and engines. To encode the behaviour this node uses a state machine. Each state will encode one part of the behaviour and switch to other states when new behaviour is needed. The full behaviour is explained on [this page] (../wiki/behaviour).  
This state machine is very powerful due to its simple structure. The active state will get an update call from the machine at a set interval and the state now can decide what the next state should be. This decision is made based on querying sensor data via the static SensorData class. A state could for example check if the robot is obstructed or free to drive.