# Raspberry pi setup #

> ##*NOTE: The installation of OpenCV is not tested on the actual hardware but should work. The commands for the installation are therefore placed in a quote block like this text is.*##

- download the raspbian [image] (https://www.raspberrypi.org/downloads/raspbian/)

### Set raspi-config settings and swap size ###
- `sudo raspi-config`
- Change the keyboard layout (if needed, default is UK) in Localization.
- Enable ssh, spi and i2c in the advanced settings.
- Expand the file system to fully use the sd-card
- `<Finish>` to close the config utility
- `sudo nano  /etc/dphys-swapfile`
- change `CONF_SWAPSIZE=100` to a higher value (1024 works for sure, 512 gave some issues)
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
- `cd ~`
- `git clone https://github.com/ACRTUDelft/ACRTUDelft.git`

### Install the dependencies ###
- cUrl
 - `sudo apt-get install libcurlpp-dev`
- WiringPi
 - `mkdir  ~/.wiringPi/`
 - `cd ~/.wiringPi/`
 - `git clone git://git.drogon.net/wiringPi`
 - `cd wiringPi`
 - `git pull origin`
 - `./build`
 - `sudo pip install wiringpi2`
 - test installation using `gpio readall`
- Gnome terminal
 - `sudo apt-get install gnome-terminal`

> - OpenCV-dev
>  - `sudo apt-get install libopencv-dev`

### Install ROS ###
- Follow the steps for installing ROS [here] (http://wiki.ros.org/ROSberryPi/Installing%20ROS%20Indigo%20on%20Raspberry%20Pi)
 - Use the commands for `Raspbian Jessie`
 - In step 3.1, install the `robot` installation instead of `ROS-Comm` or `Desktop` as described in the blue box.
 - In step 3.2.1, skip all the dependencies but install the [patch] (https://groups.google.com/forum/#!msg/ros-sig-embedded/26XlDtZhyNs/OexZAx6BCBcJ) (scroll down in the thread for instructions on how to apply the patch) linked below `collada-dom-dev`.

- Install the ROS QT tools:  
 `sudo apt-get install ros-indigo-qt-ros`

> - Potential fix for all missing dependencies:
>  - `rosinstall_generator cv_bridge image_transport turtlesim qt_ros --rosdistro indigo --deps --wet-only --exclude roslisp --tar > indigo-custom_ros.rosinstall`
>  - `wstool init src indigo-custom_ros.rosinstall`
>  - `rosdep install --from-paths src --ignore-src --rosdistro indigo -y -r --os=debian:wheezy`
>  - `catkin_make`

### Build the workspace ###
- `cd ~/ACRTUDelft/catkin_ws`
- `catkin_make`
