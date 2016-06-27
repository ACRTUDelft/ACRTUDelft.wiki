#keyboard_sensors#
|||
|---|---|
| Package | acr_debug |
| Language | Python |
| Subscribed to | |
| Publishes on | - `sensor_camera` <br> - `sensor_ultrasonic` <br> - `sensor_module` <br> - `sensor_battery` |

This node is used as a substitute for all the sensors connected to the robot. All sensors are substituted by keypresses that will trigger the same data input. This way one can simulate the behaviour of the robot without the  sensors connected. 

## Controls ##
**Change the angle of interest**    
w : straight  
a : to the left  
d : to the right  
s : none  

**Trigger the ultrasonic sensors**  
1-4 : module 1-4  
r : increase range  
f : decrease range  

**Trigger module OK/FULL**  
u/j : module 1  
i/k : module 2  
o/l : module 3  

**Change battery level**  
t : increase battery level  
g : decrease battery level  