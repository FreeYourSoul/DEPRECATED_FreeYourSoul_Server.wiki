# Authentication Documentation

## Introduction
The Authentication channel of the Gateway is used by two sort of client,
* **Gamers :** client that play the game and interact with the server in order to try to have fun
***

* **Servers :** Internals servers (Database server + Games & Fight Broker servers)

Servers are registering themselves to the gateway, which acknowledge them in order to use them for the gamers.
For Cluster server (fight and games node), they register themselves to their broker, and the broker register to the Gateway.
So if a node of a cluster is down, at the reboot, it re-connect to the broker (so it is transparent to the Gateway).

**Note : However the protocol is for a broker (with the gateway) and the same for a node (with the broker)**
 
***

## Authentication

### Gamer authentication

![](https://www.planttext.com/plantuml/img/XP9DRiCW48Ntd68EK5_0gfk_IbNMES44Znfa0nOpnCtj2oPExQPITy1xm_jcOCk2GQBj5Mhn0JxGKb3anCWjROH6lAaM1S_81EzfSQ9mNLei7Vh8Gc4VV9S4ZE9TjEUqR1hO8niDkoZPhr6CTz0qQeg1wcsEg6777QJIomj4Jj8mjkgkhMmdl59n60T3GZVOW_REaSvtBsj-O6iuSYcYByC2cxpdIO8umEQEyrfL2nxTEJ_sr7xQX9vRoIOuFAB-RcEX9y2IiMxarxpgcHvqRtBIR2uqJsvyS16CHYwG7-V_KQr6zDJiTCJbgYsvDls7Rm00)

_@startuml_
_actor Gamer_
_entity Gateway_
_database DataServer_
_entity GameClusterBroker_
_autonumber_
_== Basic Autentication ==_
_Gamer -> Gateway: Ask auth, user pwd_
_Gateway -> Gateway: Save user in partial connection_
_Gateway -> DataServer: Is user exist ? Is server up ?_
_Gamer <-- Gateway: Acknowledgment_
_== Game Connection ==_
_Gamer -> Gateway: Connection in server_
_Gateway -> GameClusterBroker: connect client_
_Gateway <-- GameClusterBroker: acknowledge with data_
_Gateway -> Gateway: Save user in connection_
_Gamer <-- Gateway: Gamers data_
_@enduml_