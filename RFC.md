# FyS Protocol(FySP) doc 

## op code (bin)  : int value : meaning 

The Op Code is on 2 bytes :  
Example of display of opcode  

|**OP Code** | Int Val | link |  Sender
|--------|---------|------|--------|  
**00000000 00000000** | 0000       | label   | Server/Client 


OPCODE < 1000 : Client to Gateway Server  
OPCODE > 1000 : Gateway Server to Client  

OPCODE > 2000 : Cluster to Gateway Server  
OPCODE > 1000 & < 2000 : Gateway Server to Cluster   


---

**Authentication**      
  
|OP Code | Int Val | link | Sender |
|--------|---------|------|--------|
00000001 00101101 | 0301 | [Handshake](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/Authentication#handshake-exception-of-the-general-case-message-format)|Client  
00000101 00010101 | 1301 | [Acknowledgement](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/Authentication#handshake-exception-of-the-general-case-message-format)|Server    
00000001 00101110 | 0302 | [Connection game server](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/Authentication#handshake-exception-of-the-general-case-message-format)|Client      
00000101 00010110 | 1302 | [Return Game data](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/Authentication#handshake-exception-of-the-general-case-message-format)|Server  

---

**World Interactions**  
  
|OP Code | Int Val | link | Sender |
|--------|---------|------|--------|
00000000 00000001 | 0001 | [Move](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/Authentication#handshake-exception-of-the-general-case-message-format)|Server  
00000001 00101101 | 1001 | [Acknowledge move](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/Authentication#handshake-exception-of-the-general-case-message-format)|Server  
00000000 00001011 | 0011 | [Ask Player infos](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/Authentication#handshake-exception-of-the-general-case-message-format)|Server  
00000001 00101011 | 1011 | [Get Player infos](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/Authentication#handshake-exception-of-the-general-case-message-format)|Server  

---

**Fight Interactions**   
  
|OP Code | Int Val | link | Sender |
|--------|---------|------|--------|
00000000 01100101 | 0101 | [Handshake Fight](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/Authentication#handshake-exception-of-the-general-case-message-format)|Client  
00000100 01001101 | 1101 |[Handshake + Initialization](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/Authentication#handshake-exception-of-the-general-case-message-format)|Server  
00000000 01100110 | 0102 |[Attack](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/Authentication#handshake-exception-of-the-general-case-message-format)|Server  
00000100 01001110 | 1102 |[Acknowledge Attack](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/Authentication#handshake-exception-of-the-general-case-message-format)|Server  
00000000 01100111 | 0103 |[Use Object](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/Authentication#handshake-exception-of-the-general-case-message-format)|Server  
00000000 01100111 | 1103 |[Acknowledge Object](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/Authentication#handshake-exception-of-the-general-case-message-format)|Server  
00000100 01010110 | 1110 |[Server Assault](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/Authentication#handshake-exception-of-the-general-case-message-format)|Server  
00000100 01010111 | 1111 | [Server Change state](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/Authentication#handshake-exception-of-the-general-case-message-format)|Server  

---

**Babble (Chat) Interractions**  

|OP Code | Int Val | link | Sender |
|--------|---------|------|--------|
00000000 00000001 | 0301 | [SignIn](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/Authentication#handshake-exception-of-the-general-case-message-format)|Server  
00000000 00000001 | 1301 | [Reply SignIn](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/Authentication#handshake-exception-of-the-general-case-message-format)|Server  
00000001 00101101 | 0302 | [Send](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/Authentication#handshake-exception-of-the-general-case-message-format)|Server  
00000000 00001011 | 0303 | [Whisper](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/Authentication#handshake-exception-of-the-general-case-message-format)|Server  
00000001 00101101 | 1302 | [Message Sent](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/Authentication#handshake-exception-of-the-general-case-message-format)|Server  
00000001 00101011 | 0303 | [SignOut](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/Authentication#handshake-exception-of-the-general-case-message-format)|Server  

--- 

**Server Error OpCodes**  
  
|OP Code | Int Val | link | Sender |
|--------|---------|------|--------|
00001111 10100100 | 4004 | [Command not found](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/RFC---Error#command-not-found-error-opcode--4004)|Server  
00001111 10100001 | 4001 | [Unauthorized action](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/RFC---Error#command-not-found-error-opcode-4001)|Server  
00001111 10100011 | 4003 | [Action refused](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/RFC---Error#action-refused-error-opcode-4003)|Server  
00001111 10101010 | 4010 | [Game server unavailable](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/RFC---Error#game-server-unavailable-error-opcode-4010)|Server  
00001111 10101011 | 4011 | [Fight server unavailable](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/RFC---Error#fight-server-unavailable-error-opcode-4011)|Server  
00001111 10110101 | 4021 | [Babble channel unknown](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/RFC---Error#babble-channel-unknown-error-opcode-4021)|Server  
00001111 10110010 | 4022 | [Babble channel : auth failed](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/RFC---Error#babble-channel--auth-failed-error-opcode-4022)|Server  