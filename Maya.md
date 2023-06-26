## Installation
Predefined module is available in `mayaModule` folder. It contains `Skeleposer Editor` and the plugin compiled for Maya 2019-2024. <br>
Just put the content to your `MAYA_MODULE_PATH` (like `My documents/maya/modules`) and load `skeleposer.mll` from Plugin Manager in Maya.

Once the module is loaded, run the following python script to show `Skeleposer Editor` window:
```python
import skeleposerEditor
skeleposerEditor.skeleposerWindow.show()  
```

### Compile from scratch
You need **Visual Studio**, **CMake** and **Maya Devkit** for version you want to compile for.<br>
Devkit can be found on Autodesk official website: [https://www.autodesk.com/developer-network/platform-technologies/maya](https://www.autodesk.com/developer-network/platform-technologies/maya)

## Basic workflow

1. Create a skeleton for your mesh and skin it as usual.
2. With `Skeleposer Editor` create Skeleposer node and add joints to it.
3. Start adding poses and paint skin weights at the same time.
4. Refine poses, add corrective or inbetween poses when needed.
5. Once done, add blend shapes for specified poses if required (e.g. maintain volume).
6. Connect poses with controls using drivers.

If you need to work with Skeleposer in engines, do the following:
1. Export data to a json file within `Skeleposer Editor` (context menu `File -> Save`).
2. Export your mesh to FBX with morph targets.

## Additional nodes
There are some other nodes provided by the plugin. 
* **stickyMatrix**.<br>
  This node is used to make "sticky rig" for two independent transforms. It's useful for eye blink, sticky lips (zip) and other stuff.<br>
* **blendMatrix**.<br>
  This node can be used to *blend* two matrices with the following approach:<br>
  a) Translation is linear.<br>
  b) Rotation is blended with slerp.<br>
  c) Scale is linear.<br>

## Splitting poses
You can create a complex pose and then get smaller poses from it by 'subtracting' unnecessary bones. It's called splitting and can be found on Split tab in `Skeleposer Editor`. Pattern/value pair specifies what each pose takes from the parent pose. Pattern matches bone names and value is the bone weight.

![splitting](https://github.com/azagoruyko/skeleposer/assets/9614751/81797e13-dac9-451d-962b-1fb09f550cd9)

If you specify a blendShape node, then blend shape targets are also be split into smaller targets by each pose's influence.<br>
To make this work make sure that blend shape targets' names match Skeleposer poses' names.

## Layering
![image](https://github.com/azagoruyko/skeleposer/assets/9614751/e72f623f-0766-482d-9dc1-0b51a8b697b7)

You can add Skeleposer on top of the existing rigs. It works by duplicating the joint's hierarchy and connecting the older one to baseMatrices of Skeleposer. Skinning weights are transferred from older bones to the newer ones. Then you can add poses on top of the older skeleton. Don't forget to rename newer bones to avoid name clashing.
Here is an example.

![layering](https://github.com/azagoruyko/skeleposer/assets/9614751/1799fea2-b1a0-4b25-b8a1-154ffb0e01e2)

Skeleposer Reference for Maya on youtube: https://www.youtube.com/watch?v=A_Lm9DGlcpE