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
  
The following diagram is explaining what happens when players are entering the area of effect of another World Server and what happens when entering the section (area of responsibility) of this World Server.
  
[PlantUML Link](https://github.com/FreeYourSoul/FreeYourSoul_Server/blob/master/Utils/resource/PlayerWorldServerSwitch.puml)  
![](https://www.planttext.com/plantuml/img/fLPDZzem4BtdLymH9DZU4T2jKBNQotRLtQeNBYQPW4KOKzk1qb_ViHq79njMNJNY0FPyl7apyyAziKBR-b1b8hTAmtCbBgWp92lj1NugNHKlg4_NemTXyImkyUStkqCTB1vfLTN6igcehQBwiE6lYmMiTfZluIlnZQGjFA7SxZQASmKtWCKY2sbXkanJpXeqS50dzimSH7dY_1rSoVSt_ey661ySGnX984Wvm622FPObvXQ4Hl6v7wWfTCRu1MqnelsElseq5aP7PQILYXwBSO8iqfC1FvmCeSBIpk2LORogFH980mBC4NDPoXmK8PHAh-bPuvHvspbUS-42msY-MJ9cfGlEQvKBjoO-4oLx51mbHSpt1haKRn6nWIhPB9G__xHPZkyyhWPahqhN9Lb6QXYciRAg8065XNTFqywdqskC4RkNGbQrnZ5ywHRZpXj_zmosCbusRNUnE-tyGFm2RsOOglu12RKpzZtgcmqD-SorGvON83p70HjPvpqEpM_p3ww8inYwk9rEurPwYoGXJyTPSATvhIg-7EZEjKGtOCnPGfdxfDjWwZn7Os8LFHe7oyWIWpZwlJqApMpfYbHjvGb17c5JMxw29kUDjhNoe6wGir94lCb-QpXQTpQu8In3BsTfyrqgEebC_PF-_AVy60_0zQhXUr1sXkjxwf0dj7Ri2Gk_9y2dSTi3gGsLxpVkOxCNnC55fn3UQsaSlO3AP8dSjMhYwhTNtMk6C6dEci8rwzSUySX3g7akh3SdBpvAopzO-7rIT9VoDLrswFv1gOAsl8zI3TLOrWRN92bN1mUUUui7Te43ZxxOOcS61wdhgNfUQ-tysohtUBGJFzUvVtCmT1FqlITPtkEzWbfLkkNSzOsRrWnJyzwAcpRXET7MlH6SW8GH7A_fmTscCpYGAuXYTcixitkaWlz2_0K0)