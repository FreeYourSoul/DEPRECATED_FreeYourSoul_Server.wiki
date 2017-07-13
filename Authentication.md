# Authentication Documentation

 :octocat: :octocat:

## Introduction
The Authentication channel of the Gateway is used by two sort of client,
* **Gamers :** client that play the game and interact with the server in order to try to have fun
***

* **Servers :** Internals servers (Database server + Games & Fight Broker servers)

Servers are registering themselves to the gateway, which acknowledge them in order to use them for the gamers.
For Cluster server (fight and games node), they register themselves to their broker, and the broker register to the Gateway.
So if a node of a cluster is down, at the reboot, it re-connect to the broker (so it is transparent to the Gateway).

**Note : However the protocol is the same for a broker (with the gateway) and for a node (with the broker)**
 
***

## Authentication

### Gamer authentication

![](https://www.planttext.com/plantuml/img/XP9BReGm38RtdC87A1T0fVEgLCrwfEuzYTM9204b3dHktmGAX2cZhl9mVjlVx-mTesLVwmm5DnO-i2QRaM75zt1Wwl6UIMIyeYDu3viBsIvzKjD9UyTaZxQfGW0zDyRNrx0jIpYYKm8EdkDxWQmQ0sMP3MKWVvjA571m5GJfxGMy2w6sbx4ZrONutCVlkj9TiADHeWoqWKMX1j4OGo8MIpLBzmMStIYYR-KOTl7iXX3u5dPBwOHuolIQvwjKdwYL7CWoITl221jb2wseJDDhabzrC2RLJQp1kwY3quooxLiI3mQC3Fyuzp2nOh8BX5QncqJzEDpKWur4E6CHz8fl47_EckvPngSpNStoZv73bTkeCtBloSZmkNy0)

'''  
@startuml  
actor Gamer  
entity Gateway  
database DataServer  
entity GameClusterBroker  
autonumber  
== Basic Autentication ==  
Gamer -> Gateway: Ask auth, user pwd  
activate Gateway  
Gateway -> Gateway: Save user in partial connection  
Gateway -> DataServer : Is user exist ? Is server up ?  
activate DataServer  
Gateway <-- DataServer: Validation  
deactivate DataServer  
Gamer <-- Gateway: Acknowledgment  
deactivate Gateway  
== Game Connection ==  
Gamer -> Gateway: Connection in server  
activate Gateway  
Gateway -> GameClusterBroker: connect client  
activate GameClusterBroker  
Gateway <-- GameClusterBroker: acknowledge with data  
deactivate GameClusterBroker  
Gateway -> Gateway: Save user in connection  
Gamer <-- Gateway: Gamers data  
deactivate Gateway  
@enduml  
'''# 

At Authentication, the DataServer generate a token that will be used for the communication.

### Server authentication

Different Servers (game server, fight server..) are connected to the Gateway, the gateway forwards gamer's messages to them afterwards.  
Servers send information to the gateway, in a specific channel (called the forward channel) to inform player.

***
## RFC : FySP

**General case Message Format :**
  
OPCODE(short : 2 bytes)  
TOKEN(string : 6 bytes)
[Depend on the OPCODE] :
in case of String, a 4 bytes integer (int) predate the string to determine the number of character

### Handshake - Login (Exception of the General case Message Format)
Initialization of the connection with the Babble component  

| Name | Description | Size | Type Size |
| --- | --- | --- | --- |
| OP Code | 00000011 00000001 | 1 | byte |
| PSEUDO_SIZE | user size string  | 1 | byte |
| PSEUDO_STR | user string | x | bytes |

### Logout 

Logging out from the connection with the Babble component  

| Name | Description | Size | Type Size |
| --- | --- | --- | --- |
| OP Code | 00000011 00000100 | 1 | short |
| PSEUDO_SIZE | user size string  | 1 | byte |
| PSEUDO_STR | user string | x | bytes |

### Send Message
Send a message to a specific channel  

| Name | Description | Size | Type Size |
| --- | --- | --- | --- |
| OP Code | 00000011 00000010 | 1 | short |
| TOKEN | User Token | 8 | bytes |
| CHANNEL_SIZE | Channel size string  | 1 | byte |
| CHANNEL_STR | Channel string | x | bytes |
| SIZE_MSG | Message size string | 1 | byte |
| MSG_STR | Message string | x | bytes |


### Whisper Message
Send a message to a specific user  

| Name | Description | Size | Type Size |
| --- | --- | --- | --- |
| OP Code | 00000011 00000011 | 1 | short |
| TOKEN | User Token | 8 | bytes |
| CHANNEL_SIZE | User size string  | 1 | byte |
| CHANNEL_STR | User string | x | bytes |
| SIZE_MSG | Message size string | 1 | byte |
| MSG_STR | Message string | x | bytes |


