##Player - GUI Setup
***
<ul class="hList">
  <li>
    <a href="#click" class="menu">
      <h2 class="menu-title">animals</h2>
      <ul class="menu-dropdown">
        <li>cat</li>
        <li>dog</li>
        <li>horse</li>
        <li>cow</li>
        <li>pig</li>
      </ul>
    </a>
  </li>
</ul>  

This process is quite lengthy but when complete should have the following:

- Main Menu
- Save/Loading
- Input Editer
- Death Screen
- Inventory Menu
- Health Bar
- Incontestables Screen

GUI Button Layout Selection:

![](http://i.giphy.com/ac8XdbHezY18Y.gif)

GUI Resolution and Quality Options:

![](http://i.giphy.com/Rpziztm5CaehW.gif)

GUI Mouse Options & Load Game:

![](http://i.giphy.com/rgcP1IA8WtKr6.gif)

###Table of Contents
- [Hierarchy Setup](#Object)
  - [Root Object Setup(GUI)](#GUI)
  - [HealthBar](#Health)
  - [Inventory](#Inventory)
  - [ObjectivesList](#Objectives)
  - [PopUpText](#Popup)
  - [Conditionals](#Conditional)
  - [Menu](#Menu)
  - [LoadingScreen](#Loading)
  - [PuzzleLockUI](#Puzzle)
  - [DeathLoadGameScreen](#DeathScreen)
  - [PlayerDeathScreen](#PlayerDeadScreen)
  - [QuitScreen](#Quit)

####Hierarchy Setup <a name="Object"></a>
***
1. Open the Prefabs > Core folder
2. Make a prefabs/assets folder in your Unity project
3. Add the GUI.prefab file to that folder
4. Drop that prefab into your scene

If done correctly you should have a prefab with a bunch of broken links but its hierarchy setup like the following:

![](http://i.imgur.com/Ms3rHlk.jpg)

####Root Object Setup(GUI) <a name="GUI"></a>
***
Important notes about this object:

**Tag**:GUIParent

**Layer**:UI

It uses the following scripts. Click the links for more information about each of them or look in the Script Docs:
- [UISounds](https://github.com/wesleywh/GameDevRepo/wiki/Scripts.UISounds)
- [QualityOptions](https://github.com/wesleywh/GameDevRepo/wiki/Scripts.QualityOptions)
- [ReassignButton](https://github.com/wesleywh/GameDevRepo/wiki/Scripts.ReassignButton)
- [ExitGame](https://github.com/wesleywh/GameDevRepo/wiki/Scripts.ExitGame)
- [LoadOrSaveGame](https://github.com/wesleywh/GameDevRepo/wiki/Scripts.LoadOrSaveGame)
- [DontDestroy](https://github.com/wesleywh/GameDevRepo/wiki/Scripts.DontDestroy)
- [PlayerDeath](https://github.com/wesleywh/GameDevRepo/wiki/Scripts.PlayerDeath)

![](http://i.imgur.com/o2p9Rz8.jpg)

####HealthBar<a name="Health"></a>
***

**Tag**: UIHealthbar

**Layer**: UI

Healthbar Hierarchy:

![](http://i.imgur.com/FyuL2bA.jpg)

The only script is used by GUI > Healthbar > Mask > RedBar

- [UIHealthBarManager](https://github.com/wesleywh/GameDevRepo/wiki/Scripts.UIHealthBarManager)

####Inventory <a name="Inventory"></a>
***

**Tag**: UIInventory

**Layer**: UI

Hierarchy Setup:

![](http://i.imgur.com/96HazoR.jpg)

The GUI > Inventory > Box gameobject is simply where I design my UI box. This can be completely removed if you like and isn't required for anything.

However, the "icons" and "text" gameobjects must be setup like this exactly! The "icons" and "text" gameobject are just holders. "icon1" - "icon5" all just have the UIImage component on them. "text1" - "text5" have a UIText and "InventoryText" Script on them. The inventory text's "Button To Show" should be set to the text number. So "text1" should have "Button To Show" set to "Inventory Slot 1" and 2 set to "Inventory Slot 2" etc.

Read more about the script here:

- [InventoryText](https://github.com/wesleywh/GameDevRepo/wiki/Scripts.InventoryText)

####ObjectivesList <a name="Objectives"></a>
***

**Tag**: ObjectivesList

**Layer**: UI

This gameobject only needs to have a blank UIText Component attached to it. This object should be enabled.

####PopUpText<a name="Popup"></a>
***

**Tag**: PopUpText

**Layer**: UI

This gameobject needs to have a blank UIText Component attached to it and the "SyncObjectivesList" script. This object should be enabled. This object is used both to display the objectives list and additional action pop up text (called by other scripts).

Read about the "SyncObjectivesList" Script here:
- [SyncObjectivesList](https://github.com/wesleywh/GameDevRepo/wiki/Scripts.SyncObjectivesList)

####Conditionals <a name="Conditional"></a>
***
Hierarchy Setup:

![](http://i.imgur.com/RL4MBR9.jpg)

Conditionals: No Special Setup
 - ScrollUI: No Special Setup
   - Scroll: UIImage (for paper scroll effects)
   - Text: UIText component
   - Close Hint: UIText Component, "DisplayBasedOn" script
   - Close Button: UIText Component, "ReplaceText" Script, "DisplayBasedOn" script

Read more about these scripts here:
 - [ReplaceText](https://github.com/wesleywh/GameDevRepo/wiki/Scripts.ReplaceText)
 - [DisplayBasedOn](https://github.com/wesleywh/GameDevRepo/wiki/Scripts.DisplayBasedOn)