A lot of models can be found at: https://3dwarehouse.sketchup.com/

Openrave supports Collada version 1.5

Some models that are not in this version can be loaded by editing the .dae file in a text editor and changing the XML tag to :

`<COLLADA xmlns="http://www.collada.org/2008/03/COLLADASchema" version="1.5.0">`

This method is not guaranteed to work if the model you are trying to load has tags that are not defined in the Collada 1.5 specification. 

References:
* http://openrave.org/docs/0.8.2/collada_robot_extensions/
* https://www.khronos.org/collada/
* http://openrave-users-list.185357.n3.nabble.com/Blender-Collada-file-error-with-openrave-py-td3195486.html