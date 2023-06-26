Skeleposer works as a Control Rig node in Unreal Engine.

![skel](https://user-images.githubusercontent.com/9614751/211027037-a869ba58-f1bd-4b78-8d97-8d11f77689ca.PNG)

## Installation
In order to make it work, add the content of `UE5Plugin` folder to your UE project's plugin folder. Unreal will build the plugin when you open your project next time. The plugin should compile on UE 4.27 and above, where Control Rig is available. Once the plugin is built, load it in from plugins window in Unreal Engine.

## Basic workflow
General approach for working with Skeleposer in Unreal Engine.

1. Import FBX asset as Skeletal Mesh.
2. Create Control Rig for the asset.
3. Import the skeleton and curves to the Control Rig.
4. Create Skeleposer node and attach your json file exported from `Skeleposer Editor`.
5. Define poses you want to be activated.
6. Turn on _Use Morph Targets_ if you want automatic morph target activation by Skeleposer.
Morph target names should be the same as the poses which activate them (e.g. leftEyeOpen pose and morph target).

Next time you need updated poses in Unreal Engine, just re-export json or FBX file.

Skeleposer Reference for Unreal Engine on youtube: https://www.youtube.com/watch?v=z9SL326wLk0

Example UE project: https://drive.google.com/file/d/164A19G5XSre006YTnZ2A36FBAkE0OLIX/view