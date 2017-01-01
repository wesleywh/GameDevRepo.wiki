###Player - Object Setup
***

###Table of Contents
 - [Rain AI Overview](#Overview)
 - [Root Object Setup](#Root)
 - [Shadow Object Setup](#Shadow)

####Overview <a name="Overview"></a>
This setup assumes a FPS player setup. You can position these how you see fit.
Have an arms only object and the full body object as well. The full body will be the "shadow" but the arms will be visible.
The "arms" should be the root gameobject:

![Hierarchy](http://i.imgur.com/LOGppUM.jpg)

![Visual Setup](http://i.imgur.com/jQx4FLz.jpg)

To make the shadow effect you need to go to the mesh renderer on the gameobject and select "Shadows Only".

![Shadows Only](http://i.imgur.com/p2tqSUD.jpg)

####Root Object Setup <a name="Root"></a>
***
![Root Setup](http://i.imgur.com/MGqBqHa.jpg)

![Health & Breathing Setup](http://i.imgur.com/SWdrtap.jpg)
![Root Setup 2](http://i.imgur.com/k48hBWw.jpg)
![Movement Setup](http://i.imgur.com/bxXmz7k.jpg)

####Shadow Object Setup <a name="Shadow"></a>
***
![Shadow Setup](http://i.imgur.com/g2fqiMv.jpg)