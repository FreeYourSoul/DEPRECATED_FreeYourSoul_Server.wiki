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

![](https://www.planttext.com/plantuml/img/VLDDRy8m3BtpAtpRPTNkrTXW827EJBkRreE8DgaIfnt_Vau_86qHjpX-Vdv-JbQEqR8l2u05PcmixB0aAn5fLdoLaAd1grpao7X4Hx2Lmu5iFOQLj2cyOx9VrbpQ57essfV7DbWkOQyLAonkb6lFeJf3LaQ3063HDKy-1amAQtS18Jg_WdUIgfgyKwfgGKJgXfFKHlfIsBkkaFwKO_WCiUjolf8muXgDDT2z9qcKIE472vLtWiKHUbuSpx4ZJJOWlyKTFKmQwEyGLHEewgqobW7CBvm4qwkDUzs7ZguczeyrJ99zgq1lNrneoK7KOhx4nzK7hAb_9-W06rHCEMH6Qyg2DMEnKsMow709cnj-jljPnnuBZUBptQ8dyyFOuHaXPXTjceBo4tMauNMFL_g8SqKwRp_BFm00)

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

### Handshake (Exception of the General case Message Format)
Initialization of the connection  
* **OP Code:**  0000 0001 (1)
* **SIZE_STR:** user size string  
* **USER_STR:** user string  
* **SIZE_STR:** encoded pwd size string  
* **PWD_STR:**  encoded pwd string  



