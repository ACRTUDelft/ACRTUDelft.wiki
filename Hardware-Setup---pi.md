# Raspberry pi setup #

##*NOTE: This guide is outdated and should be updated*##
- Download the raspbian with ROS indigo [image] (http://www.mauriliodicicco.com/raspberry-pi2-ros-images/)
- Install the image on a bootable microSD  
  login: pi  
  password: raspberry

### Set raspi-config settings ###
- `sudo raspi-config`
- Change the keyboard layout (if needed, default is UK) in Localization.
- Enable ssh, spi and i2c in the advanced settings.
- reboot `sudo reboot`

### (optional) Setup the vnc server ###
- `sudo apt-get install tightvncserver`
- `tightvncserver`  
  To start the server run:  
- `vncserver :1 -geometry 1920x1080 -depth 24`
- `service lightdm stop`

### (optional) install geany ###
 - `sudo apt-get install geany`

### Clone the repository ##
- `cd ~'
- `git clone https://github.com/ACRTUDelft/ACRTUDelft.git'

### Install the dependencies ###
- cUrl
 - `sudo apt-get install libcurl4-openssl-dev`
- common_msgs: 
 - `cd ~/ros_from_sources`
 - `rosinstall_generator common_msgs --rosdistro indigo --deps --wet-only --exclude roslisp --tar > indigo-custom_ros.rosinstall`
 - `wstool merge -t src indigo-custom_ros.rosinstall`
 - `wstool update -t src`
 - `rosdep install --from-paths src --ignore-src --rosdistro indigo -y -r --os=debian:jessie`
 - `sudo ./src/catkin/bin/catkin_make_isolated --install -DCMAKE_BUILD_TYPE=Release --install-space /opt/ros/indigo`
 - `rosdep install` (ignore errors)
 - `sudo pip install -U catkin_pkg`
 - `catkin_make_isolated`
- `sudo reboot`

### Build the workspace ###
- `cd ~/ACRTUDelft/catkin_ws`
- `catkin_make`

