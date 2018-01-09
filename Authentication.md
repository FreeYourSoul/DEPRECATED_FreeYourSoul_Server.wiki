# Authentication Documentation

## Introduction
The Authentication channel of the Gateway is used by two sort of client,
* **Gamers :** client that play the game and interact with the server in order to try to have fun
***

* **Servers :** Internals servers (Database server + Games Broker servers)

Servers are registering themselves to the gateway, which acknowledge them (and notify other server of a new connected server) in order to forward them to the gamers.

The gateway ping the server on which it wants to forward a client, so if a node of a cluster is down, it remove it from its server register.

A Gamer authenticate on the Gateway, which select a Game server on which the gamer will connect. It forward to him the IP /port address of the game server, and a token that will be used on the Game Server as authentication token.
 
***

## Gateway > Server Selection 

**For WorldServers** : Each server that connect on the Gateway give a positionId that will be used to know where the player is in the mmo world. (Making multiple gateway sharing some world server would be possible)  

An example below explain how a world of 6000x12000 tiles could be managed by 9 differents servers connected to the Gateway.  
In order to limit the lag during a transition, the instance of the player moving from one server to another should stay alive for some time (in order to not have to repopulate the data)  

![](https://raw.githubusercontent.com/FreeYourSoul/FreeYourSoul_Server/master/Utils/resource/WorldServer_PositionID.png)

**For ArenaServer (FightServer)** : This server works as a classic cluster, the gateway take the role of load balancer and select the less jammed one.  

## Authentication

Authentication can also be called registering in case of a server connecting to the Gateway

### Gamer authentication

[PlantUML](https://github.com/FreeYourSoul/FreeYourSoul_Server/blob/master/Utils/resource/Authentication.puml)

![](https://www.planttext.com/plantuml/img/hLFBRi8m4BpdA_RMIr7lgE7HLaASgRWlyG8MYHtPwwJyVTS9UG25Ks-sTtOyCrulFAFZKEG9PcmThB0Wbv1XpMVPCDLuJXGoxj0JVCbYGwuQGmhwp8DdSX_EdgI0WQq9nKwMQGfherbZtb71Cd3ip92rDP2cINCXJ6OTOWfBVm8XERv2y58gQnMrwKhglQAEJle6JJ25jM-Rw4TxXddS-xOMIfWFF2CZ7TNxP38wdi8MSwqQcOcYPurZxIiov2BkMx8mrv2Re0IiAu93zF_YGPTltFIClDv6UtVoW7Y3LTlk03rWZPf9GMQDeQmnz82eUu3iP6oTaphGs7e_3VHKufNZpgMuAwrZ0Bjl75zU9Kv8XC5dh-rc9kwyNP1GQpxsjBFuwi17YLDkCz0asNYNEO9_otLBJk_FmrErEkFW_0768SLMRFn5pyDRa57o5Ny1)

At Authentication, the DataServer generate a token that will be used for the communication.

### Server authentication

[PlantUML Link](https://github.com/FreeYourSoul/FreeYourSoul_Server/blob/master/Utils/resource/ServerAuthentication.puml)

![](http://www.plantuml.com/plantuml/png/RLD1RiCW4BppYZqwKgtShRXDr5HHpwrw9x1kK0XOi2Jrxmk9QN3ga_5wTcPd5gyzSKVXf1aQKZJ0sm-XCrn_e3kZozKT9xpmWGchDGfIrdYu8Voh3ZwsCCc9xxb7sCR3sCq3MHDE-tXisx41De4Ig-291jgMJIMXVivo3Mpy4IB9uGbewD7V0Fr5GjLP1tH0y3qArIa1uyU4Mp0UPpn7ah_1n-U4_3rx0C4D26jCj0Ol9VRk1Kfy6kckKHZEhQkwg3RmnRMILxzCubpVGmIhkhwFMQaEEgvqSBX8uHsAz58TvQoxZPHvN6N0uRUwhgc0JXVOWB6akW4CNdAObUgNlNMq97j4KyJwiFlfwnntrY_OPwVUeK6N53wJOfdMW-I_n0hdamlcWn3eVJLQA1ZptM1hD3B-0hy0)

Different Servers (game server, fight server..) are connected to the Gateway, the gateway forwards gamer's messages to them afterwards.  
Servers send information to the gateway, in a specific channel (called the forward channel) to inform player.

***
## RFC : FySP

**General case Message Format :**
  
OPCODE(short : 2 bytes)  
TOKEN(string : 6 bytes)
[Depend on the OPCODE] :
in case of String, a 4 bytes integer (int) predate the string to determine the number of character

### Handshake (Exception of the General case Message Format)
Initialization of the connection  
* **OP Code:**  0000 0001 (1)
* **SIZE_STR:** user size string  
* **USER_STR:** user string  
* **SIZE_STR:** encoded pwd size string  
* **PWD_STR:**  encoded pwd string  



