# ROS Commands #
`<ARG>` =>  Required field  
`[ARG]` => Optional field  
`{ARG} {ARG} .. ` => Choose one 
 
## Catkin ##
| command | description |
|---|---|
|`catkin_make`| Build all files| 
|`catkin_make test`| Build and test all files|
|`catkin_make --pkg <PKG>`| Build a specific package|
|`source devel/setup.bash`| Set current workspace as ros workspace|

## ROS ##
| command | description |
|---|---|
|`roscore [&]` | Start the ROS core [on a separate thread] |
|`killall roscore` | Stop the ROS core after starting with '&' |
|`rosrun <PKG> <EXEC>` | Run <EXEC> from package <PKG>
|`rostopic list` | List active topics |
|`rostopic echo <TOPIC>` | Print all traffic on a topic |
|`rostopic type <TOPIC>` | Message type of a topic |
|`rostopic pub <TOPIC> <TYPE> <MSG>` | Send a message on a topic |
|`rosrun rqt_graph rqt_graph` | Visualize ROS graph |
|`rosnode list` | List active nodes |
|`rosnode info <NODE>` | Show node information |
|`rosrun turtlesim turtlesim_node` |  Start the turtle |
|`roslaunch <PKG> <LAUNCH_FILE>`| Run a launch profile the given package <br> *Do not forget to add the `.launch`-suffix to the file name* |