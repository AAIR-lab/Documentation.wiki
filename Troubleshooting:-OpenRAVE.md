**1. Loading Fetch Robot Model**
TODO



***

**2. Common errors and how to fix them**
TODO

**3. Plugins**
OpenRave looks for the built plugin shared object files using the OPENRAVE_PLUGINS environment variable
It needs to be set like so:

`
export OPENRAVE_PLUGINS=/usr/local/lib:/usr/local/share/openrave-0.9/plugins
`

**4. FCL plugin installation**
Install libccd:-
* `sudo add-apt-repository ppa:libccd-debs/ppa`
* `sudo apt-get update`
* `sudo apt-get install libccd-dev`


