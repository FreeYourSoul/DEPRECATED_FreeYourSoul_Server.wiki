# FyS Protocol doc

## op code (bin)  : int value : meaning 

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
00000000 00000010 : 0002 : [Ask Player infos](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/Authentication#handshake-exception-of-the-general-case-message-format)  
00000001 00101110 : 1002 : [Get Player infos](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/Authentication#handshake-exception-of-the-general-case-message-format)  

---

**Babble (Chat) Interractions**  
