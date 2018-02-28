**Problem:**

The robot performs the tasks correctly on the simulator but the actions does not translate well into the real world.
Bumping into objects, incorrect trajectories, frequent motor failures and other errors

Checklist of verifications to be made:
***


**1. Get your model right:**

Its likely that you will be populating your model by first creating it using a modeling tool such as sketch up and positioning them in OpenRAVE using AR tags

Ensure that the dimensions of the objects have been modeled accurately

AR tracking algorithm compares the size of the marker as seen with the camera on the robot to the size configured on the XML file (in case of ar_track_alvar package). It is possible that the size of the printed markers have been scaled by the printer software. Measure the printed maker and make corrections to the XML file. It is recommended that all markers be of the same size (not necessary, but multiple config files will have to be created).

**2. Get your transforms right**

AR tracking can spit out fuzzy readings, this jitter can be reduced if the marker is positioned at a position that lines directly in front of the robot camera and relative transform from the model origin and AR tag is computed accurately. Some components of the orientation can also be fixed for objects such as tables and furniture that lie parallel to the floor. Make sure to set the quaternion values that are valid. Use the online tool.

**3. Get your robot model joint limits right**

If you find that the robot motors cut off often or the trajectory visually looks quite different in the model and the real robot, then it is possible that your model acceleration and velocity limits are incorrect which results in trajectories that the actual robot cannot accurately execute due to various inertial effects.


