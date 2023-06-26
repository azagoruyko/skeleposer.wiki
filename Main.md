What is **Skeleposer**?

Briefly, it's like Shape Editor in Maya, but works with transforms and joints. It can be used in customization systems and facial rigs. <br>
It's especially good for game engines and real time graphics. It can be adapted to any engine, but currently only Unreal Engine is supported.

![image](https://github.com/azagoruyko/skeleposer/assets/9614751/93fda593-7993-4457-a36d-aa72737dff18)

Youtube: https://www.youtube.com/watch?v=yBulcW3-WS4

## Features
Skeleposer supports a lot of cool features that make the working process nice:
* **UI is very similar to Shape Editor**.
* **Duplicate, mirror and flip poses**.<br>
  You make a facial rig on the left side, then just duplicate & flip to mirror the rig on the right side.
  
* **Corrective poses**.<br>
  You see some poses are combined ugly? No problem, make a corrective pose just like you do it in Shape Editor!
  
* **Inbetween poses**.<br>
  It can be used to activate poses in the middle of another pose activation.

* **Drivers**.<br>
  There is a unified interface for control connections to poses.
  
* **Directories and hierarchies**.<br>
  You can duplicate, mirror and flip whole folders with poses.
  
* **Two blend modes for poses, additive and replace**.<br>
  Additive is the default mode. Replace mode can be used to replace previous transformations. <br>
  For example, such a situation occurs when you want to close wings from any position.

* **Layer to your rigs**.<br>
  You can select any joint and add its hierarchy to skeleposer as a layer.<br>
  In this case new hierarchy will be created with the skeleposer attached to it.<br>
  It's very cool thing to add some additional control over existed rigs.<br>
  [More info](https://github.com/azagoruyko/skeleposer/wiki/Maya#layering)

* **Split poses tool**.<br>
  Start from a complex pose, then subdivide it to get smaller chunk poses which can be combined together.<br>
  Any time you change the base complex pose, just one-click to update smaller chunk poses!<br>
  The cool thing here is that it supports blend shape splitting as well! Just name a target as your pose!<br>
  [More info](https://github.com/azagoruyko/skeleposer/wiki/Maya#splitting-poses)
  
* **Very fast for complex facial rigs**.<br>   

* **Final rig is very simple**.<br>
  Actually there is a single node called skeleposer does the job. It keeps all the poses each one is very lightweight.

Actually the whole facial rig can be just as simple as a sequence of poses. <br>
Skeleposer can be transferred into another character as the topology doesn't matter and initial bones positions can easily be adjusted without breaking the system.

## Versions
Currently no versions established. The core is stable (used in production) and can be considered as v1.0.0. UI is changing quite often and doesn't corrupt anything. If something incompatible published, the major version will be increased (e.g. v2.0.0).