##NPC - AI Setup
***
This makes use of the Rain AI system. This will show you how to make use of my already made AI behavior trees to setup a fully functional AI system. The animations will not work if your animator behavior tree doesn't have the correct variables setup in the correct way.
***

###Table of Contents
 [Rain AI Overview](#Overview)
 - [Install Rain AI](#Install)
 - [Setup BasicMind](#Mind)
 - [Setup Memory](#Memory)
 - [Setup MecanimMotor](#Motor)
 - [Setup MecanimAnimator](#Animator)
 - [Setup BasicNavigator](#Navigator)
 - [Setup BasicSenses](#Senses)

####Rain AI Overview <a name="Overview"></a>
***
Rain AI is a Unity Package that will allow you to build AI behavior trees with a nice GUI screen. This requires little to no code experience to complete So that's really nice.
Rain AI can be found on the Unity Asset Store and its free!:

https://www.assetstore.unity3d.com/en/#!/content/23569

They have a wiki to discuss basic concepts:

http://legacy.rivaltheory.com/wiki/

but advanced setup features are limited to almost no examples. To help you understand the basics of this though watch this youtube series to get you up to date:

 - (Basic Start 01) [https://www.youtube.com/watch?v=sQlewYFwCOU&t=1s](https://www.youtube.com/watch?v=sQlewYFwCOU&t=1s)
 - (Basic Start 02) [https://www.youtube.com/watch?v=Obp2_3FBSUQ&t=307s](https://www.youtube.com/watch?v=Obp2_3FBSUQ&t=307s)
 - (Basic Start 03) [https://www.youtube.com/watch?v=ZTi-SqewHYg](https://www.youtube.com/watch?v=ZTi-SqewHYg)
 - (Basic Start 04) [https://www.youtube.com/watch?v=K6PSHGoRSM4](https://www.youtube.com/watch?v=K6PSHGoRSM4)

Now if your interested in a bit more these will also help you:

 - (Mecanim Start 01) [https://www.youtube.com/watch?v=QYE6Z3AfyPI&t=587s](https://www.youtube.com/watch?v=QYE6Z3AfyPI&t=587s)
 - (Mecanim Start 02) [https://www.youtube.com/watch?v=b_4yMWWHyW0](https://www.youtube.com/watch?v=b_4yMWWHyW0)

Once you have watched these a lot of the following setup will make a lot more sense. However, I do a lot more than what is just mentioned in these videos because these are "basic" and I'm setting things up a bit more advanced.

####Install Rain AI <a name="Install"></a>
***
1. Download the package from the Unity asset store using the unity editor. 
2. Import
 - This will create an "AI" and "RAIN" folders. DON'T DELETE THEM!
 - It will also add a "RAIN" button on the top of the editor

![Added RAIN button](https://github.com/wesleywh/GameDevRepo/blob/master/Wiki%20Documentation/AI/rainbuttonadded.PNG?raw=true)

3. Select your NPC Object
4. Open the "RAIN" tab and select Create New > AI
 - This will add an "AI" to your selected NPC Object
5. Select your player
6. Open the "RAIN" tab and select Create New > Entity
 - This will add an "Entity" object to your player

####Setup BasicMind <a name="Mind"></a>
***
1. On your NPC Object Select the "AI" game object.
2. If not already selected, select the head picture.
3. Select the gear icon and select Import XML
4. Import all of the behavior trees included in this github repo
5. Setup like the following picture:

![Basic Mind Setup](https://github.com/wesleywh/GameDevRepo/blob/master/Wiki%20Documentation/AI/basicmindsetup.PNG?raw=true)

####Setup BasicMemory<a name="Memory"></a>
***
1. Select the AI object
2. Select the light bulb picture
3. Add the following:

![Basic Memory Setup](https://github.com/wesleywh/GameDevRepo/blob/master/Wiki%20Documentation/AI/basicmemorysetup.JPG?raw=true)

####Setup MecanimMotor <a name="Motor"></a>
***
1. Select AI Object
2. Select the feet icon
3. Add the following:

![Mecanim Motor Setup](https://github.com/wesleywh/GameDevRepo/blob/master/Wiki%20Documentation/AI/mecanimmotorsetup.JPG?raw=true)

####Setup MecanimAnimator <a name="Animator"></a>
***
1. Select AI Object
2. Select the running man icon
3. Add the following:

![Mecanim Animator Setup](https://github.com/wesleywh/GameDevRepo/blob/master/Wiki%20Documentation/AI/mecanimanimatorsetup.JPG?raw=true)

####Setup BasicNavigator <a name="Navigator"></a>
***
Nothing is changed here. The defaults will be fine.

####Setup BasicSenses <a name="Senses"></a>
***
1. Select AI Object
2. Select the Eye Icon
3. All all of the following (order doesn't matter):

![Senses Setup Part 1](https://github.com/wesleywh/GameDevRepo/blob/master/Wiki%20Documentation/AI/sensorsetup1.JPG?raw=true)

![Senses Setup Part 2](https://github.com/wesleywh/GameDevRepo/blob/master/Wiki%20Documentation/AI/sensorsetup2.JPG?raw=true)

![Senses Setup Part 3](https://github.com/wesleywh/GameDevRepo/blob/master/Wiki%20Documentation/AI/sensorsetup3.JPG?raw=true)

***
Now you should have a complete setup AI Object.