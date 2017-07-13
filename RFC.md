# FyS Protocol(FySP) doc 

The Op Code is on 2 bytes :  
Example of display of opcode  

|**OP Code** | Int Val | link |  Sender
|--------|---------|------|--------|  
**00000000 00000000** | 0000       | label   | Server/Client 

OPCODE = 0000 : Ping ( [ProbSoft in QT]() )

OPCODE < 1000 : Client to Gateway Server  
OPCODE > 1000 : Gateway Server to Client  

OPCODE > 2000 : Inter-Server Communications  

OPCODE > 4000 : Error Server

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
00000000 00000001 | 0001 | [Move](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/Authentication#handshake-exception-of-the-general-case-message-format)|Client  
00001000 00000001 | 1001 | [Acknowledge Move](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/Authentication#handshake-exception-of-the-general-case-message-format)|Server  
00000000 00010001 | 0011 | [Ask Player infos](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/Authentication#handshake-exception-of-the-general-case-message-format)|Client  
00001000 00010001 | 1011 | [Get Player infos](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/Authentication#handshake-exception-of-the-general-case-message-format)|Server  
00000000 00010010 | 0012 | [Trade Object](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/Authentication#handshake-exception-of-the-general-case-message-format)|Client  
00000000 00010011 | 0013 | [Validate Trade](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/Authentication#handshake-exception-of-the-general-case-message-format)|Client  
00010000 00010010 | 1012 | [Acknowledge Trade Validation](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/Authentication#handshake-exception-of-the-general-case-message-format)|Server  

---

**Fight Interactions**   
  
|OP Code | Int Val | link | Sender |
|--------|---------|------|--------|
00000000 00000001 | 0101 | [Handshake Fight](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/Authentication#handshake-exception-of-the-general-case-message-format)|Client  
00010001 00000001 | 1101 |[Handshake + Initialization](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/Authentication#handshake-exception-of-the-general-case-message-format)|Server  
00000001 00000010 | 0102 |[Attack](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/Authentication#handshake-exception-of-the-general-case-message-format)|Client  
00010001 00000010 | 1102 |[Acknowledge Attack](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/Authentication#handshake-exception-of-the-general-case-message-format)|Server  
00000001 00000011 | 0103 |[Use Object](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/Authentication#handshake-exception-of-the-general-case-message-format)|Client  
00010001 00000011 | 1103 |[Acknowledge Object](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/Authentication#handshake-exception-of-the-general-case-message-format)|Server  
00010001 00010000 | 1110 |[Server Assault](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/Authentication#handshake-exception-of-the-general-case-message-format)|Server  
00010001 00010001 | 1111 | [Server Change state](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/Authentication#handshake-exception-of-the-general-case-message-format)|Server  

---

**Babble (Chat) Interractions**  

|OP Code | Int Val | link | Sender |
|--------|---------|------|--------|
00000011 00000001 | 0301 | [SignIn](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/Authentication#handshake---login-exception-of-the-general-case-message-format)|Client  
00010011 00000001 | 1301 | [Reply SignIn](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/Authentication#handshake-exception-of-the-general-case-message-format)|Server  
00000011 00000010 | 0302 | [Send](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/Authentication#send-message)|Client  
00000011 00000011 | 0303 | [Whisper](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/Authentication#whisper-message)|Client  
00010011 00000010 | 1302 | [Message Sent](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/Authentication#handshake-exception-of-the-general-case-message-format)|Server  
00000011 00000100 | 0304 | [SignOut](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/Authentication#logout)|Client  

--- 

**Gateway Server <-> Database Server **  
  
|OP Code | Int Val | link | Sender |
|--------|---------|------|--------|
00000000 00000000 | 2000 | [Command not found](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/RFC---Error#command-not-found-error-opcode--4004)|Server  
00000000 00000000 | 2000 | [Unauthorized action](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/RFC---Error#command-not-found-error-opcode-4001)|Server  
00000000 00000000 | 2000 | [Action refused](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/RFC---Error#action-refused-error-opcode-4003)|Server  
00000000 00000000 | 2000 | [Game server unavailable](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/RFC---Error#game-server-unavailable-error-opcode-4010)|Server  
00000000 00000000 | 2000 | [Fight server unavailable](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/RFC---Error#fight-server-unavailable-error-opcode-4011)|Server  
00000000 00000000 | 2000 | [Babble channel unknown](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/RFC---Error#babble-channel-unknown-error-opcode-4021)|Server  
00000000 00000000 | 2000 | [Babble channel : auth failed](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/RFC---Error#babble-channel--auth-failed-error-opcode-4022)|Server  

--- 

**Server Error OpCodes**  
  
|OP Code | Int Val | link | Sender |
|--------|---------|------|--------|
01000000 00000100 | 4004 | [Command not found](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/RFC---Error#command-not-found-error-opcode--4004)|Server  
01000000 00000001 | 4001 | [Unauthorized action](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/RFC---Error#command-not-found-error-opcode-4001)|Server  
01000000 00000011 | 4003 | [Action refused](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/RFC---Error#action-refused-error-opcode-4003)|Server  
01000000 00001000 | 4010 | [Game server unavailable](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/RFC---Error#game-server-unavailable-error-opcode-4010)|Server  
01000000 00001001 | 4011 | [Fight server unavailable](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/RFC---Error#fight-server-unavailable-error-opcode-4011)|Server  
01000000 00010001 | 4021 | [Babble channel unknown](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/RFC---Error#babble-channel-unknown-error-opcode-4021)|Server  
01000000 00010010 | 4022 | [Babble channel : auth failed](https://github.com/FreeYourSoul/FreeYourSoul_Server/wiki/RFC---Error#babble-channel--auth-failed-error-opcode-4022)|Server  