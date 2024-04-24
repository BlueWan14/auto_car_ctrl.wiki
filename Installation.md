# Hardware
## Requierments
- Raspberry PI 4
- Arduino Mega 2560
- Lidar X4 from ydlidar
- TAMAYA car

## Connections
Please look at the [electrical schematic](https://github.com/BlueWan14/auto_car_ctrl/blob/main/electrical_schematic.png).
![](https://github.com/BlueWan14/auto_car_ctrl/blob/main/electrical_schematic.png)

# Sofware
## Requierments
- [ROS noetic](https://wiki.ros.org/ROS)
- [ydlidar ros driver package](https://www.ydlidar.com/dowfile.html?cid=5&type=2)
- [serial ros driver package](https://github.com/ros-drivers/rosserial)
- [Arduino IDE](https://www.arduino.cc/en/software)

## Package installation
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