Build and install the script to import the URDF and SRDF files into OpenRave
https://github.com/personalrobotics/or_urdf

Use the above script with the following processed SRDF and URDF files 

(caused due to https://github.com/personalrobotics/or_urdf/issues/33)

https://github.com/AAIR-lab/Documentation/tree/master/Resources/Fetch/OpenraveModels

```
from openravepy import *
env = Environment()
env.SetViewer('qtcoin')
RaveLoadPlugin('/usr/local/lib/openrave-0.9/or_urdf_plugin.so')
module = RaveCreateModule(env, 'urdf')
name = module.SendCommand('load /path/to/openrave-fetch.urdf /path/to/openrave-fetch.srdf')
```