# FyS Protocol(FySP) doc 

## op code (bin)  : int value : meaning 

The Op Code is on 2 bytes :  
Example of display of opcode  
**opcode bits**       : opcode int : action  
**00000000 00000000** : 0000       : label  


OPCODE < 1000 : Client to Gateway Server  
OPCODE > 1000 : Gateway Server to client  

OPCODE > 2000 : Cluster to Gateway Server  
OPCODE > 1000 & < 2000 : Gateway Server to Cluster   


---

**Authentication**      
  
00000001 00101101 : 0301 : [Handshake](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/Authentication#handshake-exception-of-the-general-case-message-format)  
00000101 00010101 : 1301 : [Acknowledgement](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/Authentication#handshake-exception-of-the-general-case-message-format)    
00000001 00101110 : 0302 : [Connection game server](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/Authentication#handshake-exception-of-the-general-case-message-format)      
00000101 00010110 : 1302 : [Return Game data](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/Authentication#handshake-exception-of-the-general-case-message-format)  

---

**World Interactions**  
  
00000000 00000001 : 0001 : [Move](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/Authentication#handshake-exception-of-the-general-case-message-format)  
00000001 00101101 : 1001 : [Acknowledge move](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/Authentication#handshake-exception-of-the-general-case-message-format)  
00000000 00001011 : 0011 : [Ask Player infos](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/Authentication#handshake-exception-of-the-general-case-message-format)  
00000001 00101011 : 1011 : [Get Player infos](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/Authentication#handshake-exception-of-the-general-case-message-format)  
---

**World Interactions**  
  
00000000 00000001 : 0001 : [Move](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/Authentication#handshake-exception-of-the-general-case-message-format)  
00000001 00101101 : 1001 : [Acknowledge move](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/Authentication#handshake-exception-of-the-general-case-message-format)  
00000000 00001011 : 0011 : [Ask Player infos](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/Authentication#handshake-exception-of-the-general-case-message-format)  
00000001 00101011 : 1011 : [Get Player infos](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/Authentication#handshake-exception-of-the-general-case-message-format)  
---

**FightInteractions**  
  
00000000 00000001 : 0101 : [Handshake Fight](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/Authentication#handshake-exception-of-the-general-case-message-format)  
00000001 00101101 : 1101 : [Handshake + Initialization](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/Authentication#handshake-exception-of-the-general-case-message-format)  
00000000 00001011 : 0102 : [Attack](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/Authentication#handshake-exception-of-the-general-case-message-format)  
00000001 00101011 : 1102 : [Acknowledge Attack](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/Authentication#handshake-exception-of-the-general-case-message-format)  
00000001 00101011 : 1110 : [Server Assault](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/Authentication#handshake-exception-of-the-general-case-message-format)  
00000001 00101011 : 1111 : [Server Change state](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/Authentication#handshake-exception-of-the-general-case-message-format)  

---

**Babble (Chat) Interractions**  

--- 

**Server Error OpCodes**  
  
00001111 10100100 : 4004 : [Command not found](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/RFC---Error#command-not-found-error-opcode--4004)  
00001111 10100001 : 4001 : [Unauthorized action](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/RFC---Error#command-not-found-error-opcode-4001)  
00001111 10100011 : 4003 : [Action refused](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/RFC---Error#action-refused-error-opcode-4003)  
00001111 10101010 : 4010 : [Game server unavailable](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/RFC---Error#game-server-unavailable-error-opcode-4010)  
00001111 10101011 : 4011 : [Fight server unavailable](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/RFC---Error#fight-server-unavailable-error-opcode-4011)  
00001111 10110101 : 4021 : [Babble channel unknown](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/RFC---Error#babble-channel-unknown-error-opcode-4021)  
00001111 10110010 : 4022 : [Babble channel : auth failed](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/RFC---Error#babble-channel--auth-failed-error-opcode-4022)  