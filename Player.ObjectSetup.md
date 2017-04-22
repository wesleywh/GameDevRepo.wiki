### Player - Object Setup
***

### Table of Contents
 - [Overview](#Overview)
 - [Root Object Setup](#Root)
 - [Shadow Object Setup](#Shadow)
 - [Camera Object Setup](#Camera)

#### Overview <a name="Overview"></a>
***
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

#### Root Object Setup <a name="Root"></a>
***
**Tag**: Player

Root Object setup (According to the picture example this is "FPSArmsOnly"):
![Root Setup](http://i.imgur.com/MGqBqHa.jpg)

To get an example of what each of these scripts do be sure to look in the scripts docs or follow these links:

- [Animator Setup](https://github.com/wesleywh/GameDevRepo/wiki/Player.AnimatorSetup)
- [Breathing Controller](https://github.com/wesleywh/GameDevRepo/wiki/Scripts.BreathingController)
- [Health](https://github.com/wesleywh/GameDevRepo/wiki/Scripts.Health)
- [Mouse Look](https://github.com/wesleywh/GameDevRepo/wiki/Scripts.MouseLook)
- [Movement Controller](https://github.com/wesleywh/GameDevRepo/wiki/Scripts.Movement)
- [FootStepKeyFrame](https://github.com/wesleywh/GameDevRepo/wiki/Scripts.FootStepKeyFrame)
- [AnimController](https://github.com/wesleywh/GameDevRepo/wiki/Scripts.AnimController)

#### Shadow Object Setup <a name="Shadow"></a>
***
![Shadow Setup](http://i.imgur.com/g2fqiMv.jpg)

For example setups and in-depth details about these scripts follow the links or look at the Script Docs.
- [Animator Setup](https://github.com/wesleywh/GameDevRepo/wiki/Player.AnimatorSetup)
- [FootStepKeyFrame](https://github.com/wesleywh/GameDevRepo/wiki/Scripts.FootStepKeyFrame)

#### Camera Object Setup <a name="Camera"></a>
***
Camera Hierarchy

![Camera Hierarchy](http://i.imgur.com/QseyWrn.jpg)

Root Camera Object setup

**Tag**: CameraHolder

![Root Camera Object Setup](http://i.imgur.com/lyAv3l8.jpg)

You really only need 2 child objects of the Camera Object. One should be for the actual camera and another for the flashlight.

Child Camera Object (Object that holds the camera):

**Tag**: PlayerCamera

![Child Camera Object](http://i.imgur.com/tmgV0bh.jpg)

This also has a custom Animation object (completely optional). This is to produce a slight camera sway that gives a bit more life to your camera. 

![Animation Setup](http://i.imgur.com/lxRlNMx.jpg)

This is important to note that this is using the Legacy system. Basically this is an animation that I made myself. This is simple to make and I leave this to your discretion. 

Flashlight Object:

**Tag**: PlayerFlashlight

![FlashLight Object](http://i.imgur.com/SlYnAfq.jpg)

For specific setups and how to use each script follow the links or look in the Scripts Docs.
- [HeadBobber](https://github.com/wesleywh/GameDevRepo/wiki/Scripts.HeadBobber)
- [MouseLook](https://github.com/wesleywh/GameDevRepo/wiki/Scripts.MouseLook)
- [FlashLight](https://github.com/wesleywh/GameDevRepo/wiki/Scripts.Flashlight)
- [CameraShake](https://github.com/wesleywh/GameDevRepo/wiki/Scripts.CameraShake)
- CameraController - Legacy. No Longer needed.
- [CameraMotionBlur](https://github.com/wesleywh/GameDevRepo/wiki/Scripts.CameraMotionBlur)
- [Antialiasing](https://github.com/wesleywh/GameDevRepo/wiki/Scripts.Antialiasing)
- [SunShafts](https://github.com/wesleywh/GameDevRepo/wiki/Scripts.SunShafts)
- [VignetteAndChromaticAberration](https://github.com/wesleywh/GameDevRepo/wiki/Scripts.VignetteAndChromaticAberration)