## What is Babble ?

## Babble RFC (FySP)

### Login (Exception of the General case Message Format)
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


