Fetch can be moved around using a pre-built map.

**IMPORTANT:**
Before you begin, Fetch can move quite fast giving you less time to react. The robot can be stopped in its tracks by holding down the deadman button on the control pad. Perfect this **_before you begin_** as things can go haywire.

Here is what you should do to set up navigation:

1. Create a map of the environment after fixing the position of the objects in it.
Use the map builder provided by the fetch_navigation package. Visualize the map in rviz making sure that its working

 `roslaunch fetch_navigation build_map.launch`

Once you are happy with the map save it by opening another terminal and running:

`rosrun map_server map_saver -f <map_directory/map_name>`

2. The above process will generate a yaml file for configuraition and an associated pgm file that stores the map. You now need to specify the regions of the map where you do not want the robot to be in. This is called the keep-out region. To create the keep-out map, duplicate both the yaml and pgm file and edit the pgm image by blacking out the regions in the map(gimp image editor works well). You now have 4 files associated with mapping.

3. Add the following to you launch file to start the navigation node, making sure all the paths are correct
```
<include file="/path/to/fetch_nav.launch" >
    <arg name="map_file" value="/path/to/map.yaml" />
    <arg name="map_keepout_file" value="/path/to/keepout.yaml" />
    <arg name="use_keepout" value="true" />
  </include>
```

4. Once the launch file is executed, move fetch to a safe location, open up rviz and point to a spot on the map using the green navigate arrow in the console. Fetch should move to that location. 