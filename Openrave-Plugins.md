## OR_RVIZ: 

Use the modified plugin found here:
https://github.com/AAIR-lab/aair-openrave-plugins

A build has already been generated, which should work if you are running on ubuntu 14.04 and ROS has been setup properly.

You will need to : source or_rviz/build/devel/setup.bash 

Test by creating an openrave env and setting the viewer to 'RViz'

env.SetViewer('RViz')
