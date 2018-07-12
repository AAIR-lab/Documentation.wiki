   27  mkdir git
   29  cd git/
   30  git clone https://github.com/personalrobotics/or_urdf.git
   31  ls
   32  cd or_urdf/
   33  ls
   34  mkdir build
   35  cd build/
   36  cmake ..
   37  cd ../../
   38  git clone https://github.com/personalrobotics/openrave_catkin.git
   39  cd openrave_catkin/
   40  mkdir build
   41  cd build/
   42  cmake ..
   43  find catkinConfig.cmake
   44  find / -name catkinConfig.cmake
   45  sudo find / -name catkinConfig.cmake
   46  find / -name catkinConfig.cmake
   47  cmake ..
   48  sudo find / -name catkin.pc
   49  cat /opt/ros/indigo/lib/pkgconfig/catkin.pc
   50  export CMAKE_PREFIX_PATH=/opt/ros/indigo
   51  cmake ..
   52  make
   53  ls
   54  make
   55  sudo make install
   56  cd ../../
   57  ls
   58  cd or_urdf/
   59  ls
   60  cd b
   61  cd build/
   62  ls
   63  rm -rf *
   64  cmake ..
   65  find / -name "srdfdom"
   66  sudo find / -name "srdfdom"
   67  sudo find / -name "srdf"
   68  sudo find / -name srdf
   69  cmake ..
   70  sudo find / -name srdfdomConfig.cmake
   71  sudo apt-get install ros-indigo-srdfdom
   72  rm -rf *
   73  cmake ..
   74  sudo apt-get install libtinyxml2-dev
   75  rm -rf *
   76  cmake ..
   77  sudo make install
   78  make
   79  sudo make install
   80  cd ..
   81  git clone https://github.com/AAIR-lab/aair-openrave-plugins.git
   82  ls
   83  cd aair-openrave-plugins/
   84  ls
   85  cd aair_or_rviz/
   86  ls
   87  cd ..
   88  cp aair_or_rviz/ ../or_rviz
   89  cp -r aair_or_rviz/ ../or_rviz
   90  ls
   91  cd ..
   92  ls
   93  cd or_rviz/
   94  ls
   95  mkdir build2
   96  cd build2/
   97  cmake ..
   98  locate openrave_catkin.pc
   99  find / -name openrave_catkin.pc
  100  sudo find / -name openrave_catkin.pc
  101  cat /usr/local/lib/pkgconfig/openrave_catkin.pc
  102  export CMAKE_PREFIX_PATH=/usr/local
  103  rm -rf *
  104  cmake ..
  105  find / -name catkinConfig.cmake
  106  sudo find / -name catkinConfig.cmake
  107  sudo find / -name catkinConfig.pc
  108  sudo find / -name catkin_config.pc
  109  sudo find / -name catkin.pc
  110  cat /opt/ros/indigo/lib/pkgconfig/catkin.pc
  111  export CMAKE_PREFIX_PATH=/usr/local:/opt/ros/indigo
  112  ls
  113  rm -rf *
  114  cmake ..
  115  make
  116  ls
  117  sudo make install
  118  cd ../../
  119  git clone https://github.com/AAIR-lab/TMP_Merged.git
