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

###Gamer authentication
