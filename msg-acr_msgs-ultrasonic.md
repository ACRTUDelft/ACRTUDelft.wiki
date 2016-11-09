# acr_msgs/Ultrasonic
Message used for sending ranges measured by the ultrasonic sensors

- `Header header`, header with the time of the message
- `byte sensor`, the sensor identifier
- `sensor_msgs/Range range`, the range data object for the measurement

## Constants
For the sensor identifiers:
```
byte U_LEFT = 0
byte U_FRONT_TOP = 1
byte U_FRONT_BOTTOM = 2
byte U_RIGHT = 3
```