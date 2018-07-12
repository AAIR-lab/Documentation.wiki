```sudo apt-get install ros-indigo-srdfdom```
```sudo apt-get install libtinyxml2-dev```

```mkdir git```
```cd git/```

```git clone https://github.com/personalrobotics/openrave_catkin.git```
```cd openrave_catkin/```
```mkdir build```
```cd build/```
```sudo find / -name catkin.pc```
```cat /opt/ros/indigo/lib/pkgconfig/catkin.pc```
```export CMAKE_PREFIX_PATH=/opt/ros/indigo```
```cmake ..```
```make```
```sudo make install```

```git clone https://github.com/personalrobotics/or_urdf.git```
```cd or_urdf/```
```mkdir build```
```cd build/```
```cmake ..```
```make```
```sudo make install```


   ```81  git clone https://github.com/AAIR-lab/aair-openrave-plugins.git```
   ```83  cd aair-openrave-plugins/```
   ```89  cp -r aair_or_rviz/ ../or_rviz```
   ```93  cd or_rviz/```
   ```94  ls```
   ```95  mkdir build2```
   ```96  cd build2/```
   ```97  cmake ..```
   ```98  locate openrave_catkin.pc```
   ```99  find / -name openrave_catkin.pc```
  ```100  sudo find / -name openrave_catkin.pc```
  ```101  cat /usr/local/lib/pkgconfig/openrave_catkin.pc```
  ```102  export CMAKE_PREFIX_PATH=/usr/local```
  ```103  rm -rf *```
  ```104  cmake ..```
  ```105  find / -name catkinConfig.cmake```
  ```106  sudo find / -name catkinConfig.cmake```
  ```107  sudo find / -name catkinConfig.pc```
  ```108  sudo find / -name catkin_config.pc```
  ```109  sudo find / -name catkin.pc```
  ```110  cat /opt/ros/indigo/lib/pkgconfig/catkin.pc```
  ```111  export CMAKE_PREFIX_PATH=/usr/local:/opt/ros/indigo```
  ```112  ls```
  ```113  rm -rf *```
  ```114  cmake ..```
  ```115  make```
  ```116  ls```
  ```117  sudo make install```
  ```118  cd ../../```
  ```119  git clone https://github.com/AAIR-lab/TMP_Merged.git```
