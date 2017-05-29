# Authentication Documentation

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

![](https://www.planttext.com/plantuml/img/XP9DRiCW48Ntd68EK5_0gfk_IbNMES44Znfa0nOpnCtj2oPExQPITy1xm_jcOCk2GQBj5Mhn0JxGKb3anCWjROH6lAaM1S_81EzfSQ9mNLei7Vh8Gc4VV9S4ZE9TjEUqR1hO8niDkoZPhr6CTz0qQeg1wcsEg6777QJIomj4Jj8mjkgkhMmdl59n60T3GZVOW_REaSvtBsj-O6iuSYcYByC2cxpdIO8umEQEyrfL2nxTEJ_sr7xQX9vRoIOuFAB-RcEX9y2IiMxarxpgcHvqRtBIR2uqJsvyS16CHYwG7-V_KQr6zDJiTCJbgYsvDls7Rm00)

@startuml  
actor Gamer  
entity Gateway  
database DataServer  
entity GameClusterBroker  
autonumber  
== Basic Autentication ==  
Gamer -> Gateway: Ask auth, user pwd  
Gateway -> Gateway: Save user in partial connection  
Gateway -> DataServer: Is user exist ? Is server up ?  
Gamer <-- Gateway: Acknowledgment  
== Game Connection ==  
Gamer -> Gateway: Connection in server  
Gateway -> GameClusterBroker: connect client  
Gateway <-- GameClusterBroker: acknowledge with data  
Gateway -> Gateway: Save user in connection  
Gamer <-- Gateway: Gamers data  
@enduml  
  
At Authentication, the DataServer generate a token that will be used for the communication.

### Server authentication

Different Servers (game server, fight server..) are connected to the Gateway, the gateway forwards gamer's messages to them afterwards.  
Servers send information to the gateway, in a specific channel (called the forward channel) to inform player.

***
## RFC

** General case Message Format :  **
  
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



