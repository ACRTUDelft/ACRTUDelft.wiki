# moduleControl #
|||
|---|---|
| Package | acr_hardware |
| Language | c++ |
| Subscribed to | - `sensor_module` |
| Publishes on | - `sensor_module` |

This node is the link between the hardware and the software for the modules. The node will read the state of the modules and publish their states (FULL/OK) on `sensor_module`. On the other hand the node also listens for messages that change the state of the modules (IDLE/INTERACT) and sends this message over GPIO to the correct module.