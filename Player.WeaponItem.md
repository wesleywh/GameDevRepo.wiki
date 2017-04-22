## Weapon Item

***

Settings for an item that represents a particular weapon or ammo. This items will be destroyed on successful pickup and will add the weapon/ammo to the players arsenal.

Note: This is used in combination with Floating Image script to make its more visual to the player.

![](http://i.imgur.com/mb5LSFg.png)

Parameter | Description
---- | ----
overridePickupSound | If supplied will play this sound when the player presses your designated pickup button inside the sphere trigger. If not supplied it will attempt to find the weapon this is for using the type and index parameters. It will search your weapon manager for the target weapon gameobject and look at that weapons equip sounds and play one. If that weapon doesn't exist or doesn't have a sound nothing happens.
pickupType | What weapon is this for? Note: if the type doesn't match then you can't pick this up. If the type is "Ammo" then you have to have at least 1 weapon equipped. If you do then it will add X number of clips to that weapon.
amount | Number of clips to add to target weapon.
weaponIndex | Index number of the weapon this is in your weaponmanager **availableWeapons** list. So if you want to equipped the weapon listed at availableWeapons[1], then type "1" here.
pickupTag | Tag of the object allowed to interact with this item
pickupString | String to display on target GUI. "**<ACTION>**" will always be replaced with your target input based on your selection from "**ReplaceActionWith**" Parameter.
uiTextTag | The target GUI element that you will be displaying your "**pickupString**" parameter
replaceActionWith | The key binding that you want to replace the text "<ACTION>" in your "pickupString" parameter.

![](http://i.imgur.com/sibjRwh.png)
![](http://i.imgur.com/BAE7EKN.png)