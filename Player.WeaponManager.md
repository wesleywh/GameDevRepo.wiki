## Weapon Manager

***

This is a list of equipped weapons, dropping weapons, and available weapons.

![](http://i.imgur.com/9a6BS2U.png)

The **equiped weapons** array should be a list of all available holding slots. That means if you want the player to only hold a max of 2 weapons only have 2 slots. If you want the player to have a max holding of 5 weapons have 5 slots. It doesn't matter if it is null. If it isn't null that means the player is currently holding that weapon. In the image above the player always contains "NoWeapon", but can't drop it because it's not in the list of available weapon drops (explained later).

Parameter | Type | Description
---- | ---- | ----