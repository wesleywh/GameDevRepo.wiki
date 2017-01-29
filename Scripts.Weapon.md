##Scripts - Weapon

###What does this do?
***
This controls all of the stats specific to this weapon. Everything from how much damage it will do, visual it produces to how much kick and what time of sounds it will make.

###Who/What is this for?
***
This is to only be placed on a weapon that is held by a player. Place a weapon exactly how you want a player to hold it in the Unity Inspector then place this script on it and fill out all of the details.

If you're not sure what a variable is used for I have placed Tooltips on each variable. Simply mouse over the variable for a quick description in the Unity Inspector window.

###Setup
***

![](http://i.imgur.com/zb9uaAW.png)
![](http://i.imgur.com/KOOj2d1.png)

Parameter | Type | Description
---- | ---- | ----
Weapon Name | string | Name of this weapon. This must match in the "WeaponManager" scripts "WeaponSelection" variable.
Anims | AnimatorController[] | List of animator controllers to send commands to.
Delay Per Shot | float | How fast the player can fire this weapon.
Damage | int | How much damage each bullet will do.
Kick Back Amount | float | How much upward Y movement will be caused to the camera each shot.
Aim Fire Spread | float | How wide of a circle of possible hit locations will be produced while aiming.
Hip Fire Spread | float | How wide of a circle of possible hit locations will be produced while not aiming.
Reload Time | float | How long after a reload is initiated before you can fire this weapon again.
Aim Speed | float | How fast the camera will move to the aim position.
Bullets Per Shot | int | How many bullets are produced each time this weapon is fired.
Bullets Left | int | How many bullets are left in the clip.
Bullets Per Clip | int | How many bullets will be set in the "Bullets Left" variable after a reload is finished.
Number Of Clips | int | How many reloads this weapon has left.
Fire Point | Transform | The location where the raycast will begin.
