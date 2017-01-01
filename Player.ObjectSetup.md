###Player - Object Setup
***

###Table of Contents
 - [Rain AI Overview](#Overview)
 - [Root Object Setup](#Root)
 - [Shadow Object Setup](#Shadow)
 - [Camera Object Setup](#Camera)

####Overview <a name="Overview"></a>
This setup assumes a FPS player setup. You can position these how you see fit.
Have an arms only object and the full body object as well. The full body will be the "shadow" but the arms will be visible.
The "arms" should be the root gameobject:

![Hierarchy](http://i.imgur.com/LOGppUM.jpg)

- FPSArmsOnly = "Root Object"
- CameraHolder = "Camera Object"
- PlayerShadow = "Shadow Object"

![Visual Setup](http://i.imgur.com/jQx4FLz.jpg)

To make the shadow effect you need to go to the mesh renderer on the gameobject and select "Shadows Only".

![Shadows Only](http://i.imgur.com/p2tqSUD.jpg)

####Root Object Setup <a name="Root"></a>
***
Root Object setup (According to the picture example this is "FPSArmsOnly"):
![Root Setup](http://i.imgur.com/MGqBqHa.jpg)

To get an example of what each of these scripts do be sure to look in the scripts docs or follow these links:

- [Animator Setup]()
- [Breathing Controller]()
- [Health]()
- [Mouse Look]()
- [Movement Controller]()
- [FootStepKeyFrame](https://github.com/wesleywh/GameDevRepo/wiki/Scripts.FootStepKeyFrame)
- [AnimController]()

####Shadow Object Setup <a name="Shadow"></a>
***
![Shadow Setup](http://i.imgur.com/g2fqiMv.jpg)

For example setups and in-depth details about these scripts follow the links or look at the Script Docs.
- [Animator Setup]()
- [FootStepKeyFrame](https://github.com/wesleywh/GameDevRepo/wiki/Scripts.FootStepKeyFrame)

####Camera Object Setup <a name="Camera"></a>
***

![Camera Object Setup](http://i.imgur.com/lyAv3l8.jpg)

For specific setups and how to use each script follow the links or look in the Scripts Docs.
- [HeadBobber]()
- [MouseLook]()