Ubuntu 14.04 is required

**_If you require OpenRAVE, ensure that it is setup and running before installing ROS, due to conflicting dependencies._**



Follow the instructions to install ROS
http://wiki.ros.org/indigo/Installation/Ubuntu

Once you have added the required sources for apt-get mentioned on the ROS installation page, install the following packages

#### Gazebo Simulation
```
sudo apt-get install ros-indigo-fetch-gazebo-demo
```

To start the simplest environment:
```
roslaunch fetch_gazebo simulation.launch
```

#### Fetch MoveIt Config
```
sudo apt-get install ros-indigo-fetch-moveit-config
```


#### AR Tracker Alvar
```
sudo apt-get install ros-indigo-ar-track-alvar
```
