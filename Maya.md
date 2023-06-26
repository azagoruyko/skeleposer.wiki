## Installation
In order to compile the Skeleposer plugin for Maya you need: **Visual Studio**, **CMake** and **Maya Devkit** for version you want to compile.

Devkit can be found on Autodesk official website: [https://www.autodesk.com/developer-network/platform-technologies/maya](https://www.autodesk.com/developer-network/platform-technologies/maya)

## Running
Once the plugin is compiled, load it in Plugin Manager and then run the following python script:
```python
import skeleposerEditor
skeleposerEditor.skeleposerWindow.show()  
```
Don't forget to add `skeleposerEditor` folder to your scripts path (or with `sys.path.append`).

## Basic workflow
With Skeleposer Editor opened, follow the steps:

1. **Create skeleposer node**.<br>
  Each node can control large number bones (joints and transforms are supported).
  
3. **Create joints and add them to skeleposer**.<br>
  You can add or remove joints any time.<br>
  Just make sure that by removing joints you also remove these joints from pose deltas.
  
4. **Work with poses**. <br>
  In practice, you work with skinCluster and poses at the same time.  
  
6. **Connect controls to the poses using drivers**.<br>
  This is a convenient way for connecting controls to poses.

Skeleposer Reference for Maya on youtube: https://www.youtube.com/watch?v=A_Lm9DGlcpE