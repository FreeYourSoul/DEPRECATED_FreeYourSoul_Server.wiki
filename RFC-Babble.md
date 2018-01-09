# RFC Babble

## Introduction

The babble module of FyS gateway is kind of the IRC of FyS game.
When a player is authenticating to the FyS server, he is automatically added in the babble process, which make players able to engage conversation across servers.  
  
The Babble server is (for now) the Gateway server on which every client keep a constant connection to. (Better separating them ? Maybe)

### Channel

Babble is based on channel, when a player is connected, he joins the "global" channel. Each server has it's own channel . Each player can communicate between each other by whisper (those are logged in order to monitor behaviors).

