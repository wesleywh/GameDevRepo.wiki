##NPC - Object Setup
***
This setup is very easy, only requiring really one script. Add the following components to the root of your NPC gameobject:

- Animator
- Audio Source
- FootStepKeyFrame (Script found here: [Github Script Link](https://github.com/wesleywh/GameDevRepo/blob/master/Scripts/Player%20%26%20NPC/FootStepKeyFrame.cs))
  - Its important to note that this requires additional setup. Setup Doc Found here: [Setup](https://github.com/wesleywh/GameDevRepo/wiki/Scripts.FootStepKeyFrame).
- Rigidbody
  - You need to "Freeze Position" X and Z
  - You need to "Freeze Rotation" X and Z
  - Use Gravity
- Capsule Collider

![NPC Object Setup](https://github.com/wesleywh/GameDevRepo/blob/master/Wiki%20Documentation/AI/npcobjectsetup.JPG?raw=true)