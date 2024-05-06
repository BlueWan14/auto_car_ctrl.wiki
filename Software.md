# Requirerments
- [ROS noetic](https://wiki.ros.org/ROS)
- [ydlidar ros driver package](https://www.ydlidar.com/dowfile.html?cid=5&type=2)
- [serial ros driver package](https://github.com/ros-drivers/rosserial)
- [timed_roslaunch package](https://wiki.ros.org/timed_roslaunch)
- [Arduino IDE](https://www.arduino.cc/en/software)

# Package installation
After installing requierments listed above, install this package with those commands :
```
cd ~/catkin_ws/src/
```
```
git clone https://github.com/BlueWan14/auto_car_ctrl.git
```
```
cd .. && catkin_make
```

Then use this command to compile ROS libraries for Arduino :
```
rosrun rosserial_arduino make_libraries.py ~/sketchbook/libraries/
```
And upload [car_motors.ino](https://github.com/BlueWan14/auto_car_ctrl/blob/main/car_motors/car_motors.ino) in the Arduino card with the Arduino IDE.