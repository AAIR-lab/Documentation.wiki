    mkdir git
    cd git/

    git clone https://github.com/personalrobotics/openrave_catkin.git

    cd openrave_catkin/

    mkdir build

    cd build/
    sudo find / -name catkin.pc
    cat /opt/ros/indigo/lib/pkgconfig/catkin.pc
    export CMAKE_PREFIX_PATH=/opt/ros/indigo
    cmake ..
    make
    sudo make install

    git clone https://github.com/personalrobotics/or_urdf.git
    sudo apt-get install ros-indigo-srdfdom

    sudo apt-get install libtinyxml2-dev
    cd or_urdf/
    mkdir build
    cd build/
    cmake ..
    make
    sudo make install


    git clone https://github.com/AAIR-lab/aair-openrave-plugins.git
    cd aair-openrave-plugins/
    cp -r aair_or_rviz/ ../or_rviz
    cd or_rviz/
    mkdir build2
    cd build2/
    
    sudo find / -name openrave_catkin.pc
    cat /usr/local/lib/pkgconfig/openrave_catkin.pc
    export CMAKE_PREFIX_PATH=/usr/local

    sudo find / -name catkin.pc
    cat /opt/ros/indigo/lib/pkgconfig/catkin.pc
    export CMAKE_PREFIX_PATH=/usr/local:/opt/ros/indigo


    cmake ..
    make
    sudo make install
    cd ../../

