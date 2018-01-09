# Authentication Documentation

## Introduction
The Authentication channel of the Gateway is used by two sort of client,
* **Gamers :** client that play the game and interact with the server in order to try to have fun
***

* **Servers :** Internals servers (Database server + Games Broker servers)

Servers are registering themselves to the gateway, which acknowledge them in order to forward them to the gamers.

The gateway ping the server on which it wants to forward a client, so if a node of a cluster is down, it remove it from its server register.

A Gamer authenticate on the Gateway, which select a Game server on which the gamer will connect. It forward to him the IP /port address of the game server, and a token that will be used on the Game Server as authentication token. 
 
***

## Authentication

Authentication can also be called registering in case of a server connecting to the Gateway

### Gamer authentication

![](https://www.planttext.com/plantuml/img/hLFBRi8m4BpdA_RMIr7lgE7HLaASgRWlyG8MYHtPwwJyVTS9UG25Ks-sTtOyCrulFAFZKEG9PcmThB0Wbv1XpMVPCDLuJXGoxj0JVCbYGwuQGmhwp8DdSX_EdgI0WQq9nKwMQGfherbZtb71Cd3ip92rDP2cINCXJ6OTOWfBVm8XERv2y58gQnMrwKhglQAEJle6JJ25jM-Rw4TxXddS-xOMIfWFF2CZ7TNxP38wdi8MSwqQcOcYPurZxIiov2BkMx8mrv2Re0IiAu93zF_YGPTltFIClDv6UtVoW7Y3LTlk03rWZPf9GMQDeQmnz82eUu3iP6oTaphGs7e_3VHKufNZpgMuAwrZ0Bjl75zU9Kv8XC5dh-rc9kwyNP1GQpxsjBFuwi17YLDkCz0asNYNEO9_otLBJk_FmrErEkFW_0768SLMRFn5pyDRa57o5Ny1)

At Authentication, the DataServer generate a token that will be used for the communication.

### Server authentication

[PlantUML Link](https://github.com/FreeYourSoul/FreeYourSoul_Server/blob/master/Utils/resource/ServerAuthentication.puml)

![](https://www.planttext.com/plantuml/img/VP71JiD034Jl-OevWaH-e6gWbK1Lpo3kxgvBhQPEjEkavEz9IfPkaU1cUPzdFDvLD0hMdUg2rSG6l7mQ1wNwbKFF8NKtP7oceV1ajAF8U1wB6Q7E6krEkx6iAcnLJAXE4rXtDcauCcaKLLNS6g1yJEW2wtZ4g7PuW0qjns-WFNlSxPi0Ep1YoqxsuZ0_JjnzGSwa7qL-rapckVWsOhPqf72DAZl3KyvUGo7dfvMk7bdoDBeiowozm3lLuY-12y__3Tw4zpuPYYBmXqJx0zsmSfWatveZw--BBikCb9vX5ohR99rfnUh7h_y2)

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



