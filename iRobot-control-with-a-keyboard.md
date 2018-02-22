![irobot](https://github.com/SMARTlab-Purdue/ros-tutorial-robot-control-vision/blob/master/images/w3_o1.png)

## ROS Launch Files   

First, run a roscore, which will act as master and establishes connections between all ROS nodes.

``` roscore ```

For Create2 robot (Roomba 600/700 series), launch the ROS drive using the following command:    

``` bash

    $ roslaunch ca_driver create_2.launch

```
![irobot](https://github.com/SMARTlab-Purdue/ros-tutorial-robot-control-vision/blob/master/images/w3_or2.png)

## Check the ROS Topics list to see if the robot drivers are publishing the state such as the odometry output in /odom, bumper sensor readings, etc.

``` bash

    $ rostopic
    $ rostopic list

```  

You can use    ``` $ rostopic pub /cmd_vel geometry_msgs/Twist <value> ``` as shown in the below image to see if your robot is responding to the velocity commands.

![irobot](https://github.com/SMARTlab-Purdue/ros-tutorial-robot-control-vision/blob/master/images/w3_or3.png)

If you change `z: 0.0` to `z: 5.0" -r 10`, you rotate the robot. The mechanism behind is, you send `geometry_msgs/Twist` messages to the topic `cmd_vel`, which the robot listens to to get forward and angular velocity inputs. 
![irobot](https://github.com/SMARTlab-Purdue/ros-tutorial-robot-control-vision/blob/master/images/w3_or4.png)

## iRobot Teleoperation with Keyboard     

Assuming you have installed the Teleoperation Twist Keyboard ROS package, run the ROS node for the Teleoperation Twist Keyboard

``` bash
    $ rosrun teleop_twist_keyboard teleop_twist_keyboard.py 
```    
    
Now you could use keys listed on the terminal interface to control the robot.
![irobot](https://github.com/SMARTlab-Purdue/ros-tutorial-robot-control-vision/blob/master/images/w3_or5.png)

`teleop_twist_keyboard` is to enable keyboard control to iRobot, reading from the keyboard input and publishing it to /cmd_vel topic with the message type geometry_msgs/Twist.  For more details on this package, visit <http://wiki.ros.org/teleop_twist_keyboard>.

## Turtlesim simulator

If you do not have a physical robot like create2, then you can still test the tutorial using a simulated turtle robot using

``` bash
rosrun turtlesim turtlesim_node 
```

Note, you will have to remap the /cmd_vel topic to /turtle1/cmd_vel if you use the turtlesim.

