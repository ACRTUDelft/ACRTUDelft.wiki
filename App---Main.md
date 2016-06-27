#ACR RCApp#
The ACR Remote Control App is an app that can be used for controlling the robot without the core running. This app works in combination with the [WiFiControls] (../node-WiFiControls) node. This node establishes the connection with the app and the robot over a WiFi connection and parses the apps data to ROS messages.  
This app can be used to test the behaviour of the robot before encoding this behaviour in the state machine. This way the suggested changes can quickly be tested on their effect on the interaction between the robot and another person.

The app has two main stages in his usage. First the user needs to connect to the robot and after that the robot can be controlled by the on-screen buttons.

## Connecting to the robot ##
The app provides you with two ways to connect to the robot. The first is by using the IPv4-address of the robot, the second is by using a 4-digit connect code. Although the app always asks for the connect code, it is possible to type in the IPv4-address in the same field.  
**4-digit connect code**  
The connect code is a simple way to encode the full address in 4 digits that are easier to remember and therefore more user friendly. The four digits are composed of the last part of the IP address and one checksum digit at the end. This checksum for an IP address in the form of `a.b.c.d` is calculated in the following way: `checksum = (a + 3b + c) % 10`. This gives this small code the power to verify the app is on the same network, and therefore also regenerate the full address using the first three digits and its own IP.

## Controlling the robot ##
The control interface of the app consists of two buttons with arrows, three numbered buttons and two sliders.
The buttons with the arrows control the linear speed of the robot (forward/backward). The speed of the robot in this axis is controlled by the second slider. The current speed is also shown below this slider. 
The other slider (between the two big buttons) is for controlling the angle of the robot. Sliding the slider left makes the robot go left and vice versa.  
Lastly the numbered buttons at the bottom of the screen are used to trigger the interact state of the module with the same id as displayed on the button.