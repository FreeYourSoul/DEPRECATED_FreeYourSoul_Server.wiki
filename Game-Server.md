# Server switching

When a player is moving in the universe, it has to switch from one server to another.
Each servers has the responsibility of an area of the universe.
![](https://raw.githubusercontent.com/FreeYourSoul/FreeYourSoul_Server/master/Utils/resource/WorldServer_PositionID.png)  

## Area of effect   

A world server is responsible for the movement and interaction of players in a section of the universe. But if a player is leaving their area, they still keep the connection alive (in case the player come back into its area fastly).  
The connection with the world server is made in what is called "The World Server area of effect", which is wider than the whole section the world server is responsible.  

*** 
  
Only one world server is responsible for one section of the map, but multiple servers area of effect can collide in the same universe area (in the diagram below, see the area of effect of World Server 2 and 4 that collide)  
  
***

![](https://github.com/FreeYourSoul/FreeYourSoul_Server/blob/master/Utils/resource/AreaOfEffectWorldServer.png)