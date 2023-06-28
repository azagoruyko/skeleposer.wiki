In Unity Skeleposer works as a usual C# script attached to GameObject.

![image](https://github.com/azagoruyko/skeleposer/assets/9614751/93ae4f07-ace1-4925-bc80-dfe749ae4bc7)

## Installation
In order to install Skeleposer for your project, place `Skeleposer.cs` file somewhere within your project's asset folder.

`Skeleposer.cs` uses [SimpleJSON](https://github.com/Bunny83/SimpleJSON) for json parsing. Make sure it's available in your project.

## Basic workflow
1. Import FBX file of your character.
2. Attach `Skeleposer.cs` to the root GameObject.
3. Set `filePath` attribute to your Skeleposer json file.<br>
   Path must be relative to `Application.streamingAssetsPath`.
3. Define poses you want to be activated.
4. In order to activate blend shapes, setup `meshWithBlendShapes` attribute.

Blend shape target names should be the same as the poses which activate them (e.g. leftEyeOpen pose and blend shape target).
Next time you need updated poses in Unity, just re-export json or FBX file.