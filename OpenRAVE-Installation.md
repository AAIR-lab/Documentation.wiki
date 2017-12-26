**Requires Ubuntu 14.04**

First, make sure the following programs are installed on your system:
```
sudo apt-get install cmake g++ git ipython minizip python-dev python-h5py python-numpy python-scipy python-sympy qt4-dev-tools
```

Next, you will need to install the following libraries from the official Ubuntu repository:
```
sudo apt-get install libassimp-dev libavcodec-dev libavformat-dev libavformat-dev libboost-all-dev libboost-date-time-dev libbullet-dev libfaac-dev libglew-dev libgsm1-dev liblapack-dev liblog4cxx-dev libmpfr-dev libode-dev libogg-dev libpcrecpp0v5 libpcre3-dev libqhull-dev libqt4-dev libsoqt-dev-common libsoqt4-dev libswscale-dev libswscale-dev libvorbis-dev libx264-dev libxml2-dev libxvidcore-dev
```


In new versions OpenRAVE defaults also require you to install the Flexible Collision Library:
```
sudo add-apt-repository ppa:libccd-debs/ppa
sudo apt-get update
sudo apt-get install libccd-dev

git clone https://github.com/flexible-collision-library/fcl.git
cd fcl
git checkout 0.5.0  # use FCL 0.5.0
mkdir build && cd build
cmake ..
make -j4
sudo make install
```

Finally Clone and build OpenRave:
```
git clone --branch latest_stable https://github.com/rdiankov/openrave.git
cd openrave && mkdir build && cd build
cmake ..
make
sudo make install
```
Add the following to ~/.bashrc
```
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$(openrave-config --python-dir)/openravepy/_openravepy_
export PYTHONPATH=$PYTHONPATH:$(openrave-config --python-dir)
```
Test:
```
openrave.py --example graspplanning
```
