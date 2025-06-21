This page goes into detail about a video game I worked on at Toxyn Games.A Demo for the game will soon be releasing on itch.io.


![image](https://github.com/user-attachments/assets/4e482aaf-933d-4dba-9ecd-ab1fefa7b45c)
Blueprint scripting is a low-code method of 

## Level Streaming
![image](https://github.com/user-attachments/assets/28401708-3968-47e2-865a-a1988ebd739b)
Level streaming is a technique used to load assets into memory when the game requests them, instead of all at once at startup. It can be compared to lazy loading content on a website. 

Instead of loading all assets in the game into memory at startup, when only load the assets that are used by the player in the level that they are currently in. This removes the redundancy of needing to reserve memory for assets that aren't being used. When the player enters the next level, the assets for that level are loaded and the assets from the previous level are de-loaded.

## Object Pooling
![image](https://github.com/user-attachments/assets/1acf70d8-14a1-4def-92fd-80929f8090d4)

Object pooling is a game development technique to perform caching on certain objects that need to instanced many times or require many versions of. 

Instead of spawning objects when they are needed (which can cause a large performance hit if there are many objects), we spawn all these objects at the beginning and assign them to an object pool. When another actor requires this object, it grabs a reference to an available object from the pool and teleports it to the actors location, acting as if the actor had spawned it itself.

This means that there is a greater load time at the start, when all the objects are loading in, but a more consistent frame time while the game is running. This is favored more for a video game, since there is an expectation of a loading phase at the start, as well as the fact that more loading during runtime can cause inconsistent frame rates and ultimately, a lesser experience for the player.
