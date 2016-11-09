# acr_msgs/ModuleState
Message used for sending the states of the modules.

- `Header header`, header with the time of the message
- `byte module`, the module identifier
- `byte state`, the state of the module

## Constants
For the module states:
```
byte MODULE_FULL = 0
byte MODULE_OK = 1
byte MODULE_IDLE = 2
byte MODULE_INTERACT = 3
```
For the module identifiers:
```
byte MODULE1 = 0
byte MODULE2 = 1
byte MODULE3 = 2
```