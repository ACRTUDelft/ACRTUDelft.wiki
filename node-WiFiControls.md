#WiFiControls#
|||
|---|---|
| Package | acr_debug |
| Language | c++ |
| Subscribed to | |
| Publishes on | - `cmd_vel` <br> - `sensor_module` |

This node will connect to the [ACR RCApp] (../wiki/app---main) on port 6000. The app will send its control data to this node and when this data is received, the data is parsed and converted to ROS messages. These messages are the messages on `cmd_vel` containing the movement of the robot and the messages transmitting the interaction and idle state to the modules on `sensor_module`.

If you are running inside a VM and you want to test this node, make sure port 6000 is forwarded to the VM.