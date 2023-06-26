Skeleposer works as a Control Rig node in Unreal Engine.

![skel](https://user-images.githubusercontent.com/9614751/211027037-a869ba58-f1bd-4b78-8d97-8d11f77689ca.PNG)

## Installation
In order to make it work, add the content of `UE5Plugin` folder to your UE project's plugin folder. Unreal will build the plugin when you open your project next time. The plugin should compile on UE 4.27 and above, where Control Rig is available.

## Basic workflow
General approach for working with Skeleposer in Unreal Engine.
1. Export poses to a json file within Skeleposer Editor in Maya.
2. Place the exported file to a Content folder of your UE project.   
3. Create Skeleposer node in Control Rig in Unreal Engine and set poses file.<br>
   **The file path must be relative to a Content folder of your project! (e.g. poses/man.json)**
4. Add poses and set corresponding weights.

Skeleposer can activate Morph targets!
If your skeletal mesh has morphs named like poses, then those morphs are activated along with corresponding poses. 

Skeleposer Reference for Unreal Engine on youtube: https://www.youtube.com/watch?v=z9SL326wLk0