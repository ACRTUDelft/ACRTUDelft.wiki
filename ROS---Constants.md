#ROS - Constants#
In the ros nodes many constants are used to encode and decode the messages sent on various channels. This way they form a simple implementation of an enum. This allows for small messages and maintains readable code. The constans are split into three sub categories: Identity, Status and Settings. Identity constants are used to identify hardware components. Status constants are used in encoding/decoding the states of various subsystems. Settings constants are used to provide a simple way to change the behaviour of the code.  
The identity and status constants are all part of the message description of the messages they belong to. This is to make sure that all nodes use the same constants for these values and it improves the code structure.
Each package/node should have a 'settings.hpp' file containing all the relevant settings and their values. Note here that the 'normal' constants are not included in this file, as they are already contained in their corresponding message file.

##Identity constants##
**module id's**  

| Module | value | relative position |
|---|---|---|
| MODULE1 | 0 | Left |
| MODULE2 | 1 | Front |
| MODULE3 | 2 | Right |

**ultrasonic sensors**  

| Sensor | value | position |
|---|---|---|
| U_LEFT | 0 | Left |
| U_FRONT_TOP | 1 | Top front |
| U_FRONT_BOTTOM | 2 | Bottom front |
| U_RIGHT | 3 | Right |

## Status constants ##
| State | value | description |
|---|---|---|
| MODULE_FULL | 0 | The module needs service |
| MODULE_OK | 1 | There is nothing wrong with this module |
| MODULE_IDLE | 2 | The module is not interacting with someone |
| MODULE_INTERACT | 3 | The module interacts with someone |

## Settings ##
| Setting | description | 
|---------|-------------|
| ULTRASONIC_MIN_DIST | The minimal distance in cm that the ultrasonic sensors should read |
| MOVE_SPEED | The movement speed of the robot, 1 is normal speed | 
| TURN_SPEED | The rotation speed of the robot, 1 is normal speed | 
| ULTRASONIC_SENSORS | Number of ultrasonic sensors used |
| MODULES | Number of modules used |