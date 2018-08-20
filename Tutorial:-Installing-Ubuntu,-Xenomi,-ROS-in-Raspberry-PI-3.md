# Overview

**Author: Evandro Sestrem**

This is a brief tutorial on how to install and run the Robot Operating System (ROS) (versions 1 and 2) on a Raspberry PI 3 model B running Ubuntu 16.04 with Xenomai 3.06.
The tutorial includes the installation and setup of Ubuntu 16.04, Xenomai 3.06 and ROS. Some of these steps are well described in other places (we indicated the links we followed when we created this tutorial).


# Ubuntu Image
1- download the Ubuntu Image for Raspberry PI:
https://ubuntu-mate.org/download/

## Ubuntu without Xenomai: 
![](https://i.imgur.com/K7mivh5.jpg)

# Enabling Xenomai Kernel

1. sudo apt-get install subversion
1. svn checkout https://github.com/thanhtam-h/rpi23-4.9.80-xeno3/trunk/prebuilt
1. cd prebuilt
1. chmod +x deploy.sh
1. ./deploy.sh  (your Raspberry can reboot automatically here)
1. cd /usr/src/linux-headers-4.9.80-v7-xeno3+/
1. sudo make -i modules_prepare
1. sudo nano /boot/cmdline.txt
1. Add below texts to the end of single-line in /boot/cmdline.txt file:<br>
 isolcpus=0,1 xenomai.supported_cpus=0x3


## Ubuntu with Xenomai:
![](https://i.imgur.com/EWXleGJ.jpg)
![](https://i.imgur.com/1Ch9eT6.jpg)

# Installing ROS 1
To install ROS 1, follow the path described in: http://wiki.ros.org/kinetic/Installation/Ubuntu

# Installing ROS 2
At the time this tutorial was written, ROS 2 must be compiled manually in order to install it on Raspberry PI. The Rasberry PI3 does not have enough memory to compile, to avoid this problem:
1. reboot your Raspberry PI 
1. add swap memory with a pen-drive

## Adding swap memory
1. plug in USB drive to your raspberry pi3
1. check device name using: <font face= "Courier-New">sudo fdisk -l</font> (you may see your usb device as /dev/sda1)
1. sudo mkswap /dev/sda1 
1. sudo swapon /dev/sda1

## Compiling ROS 2:
1. Follow the path described in https://github.com/ros2/ros2/wiki/Linux-Development-Setup
Before starting the compilation step (i.e. colcon build --symlink-install), to save memory, close all applications that are not needed, such as browser or another terminal windows.

![](https://i.imgur.com/29MbKj2.jpg)



## References:
http://www.simplerobot.net/search/label/rpi23 <br>
https://hackmd.io/s/BysaB355-

