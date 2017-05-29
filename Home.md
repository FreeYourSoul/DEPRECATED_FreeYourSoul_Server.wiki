# FreeYourSoul_Server

## What is this repository
This repository contains the FyS Gateway code.
It's the entry point of any clients trying to communicate with the game,

### A message sent by a player can take different possible channel, each of them managed by there own lock free queue (see FySMQ) and their own threads. Which means, each of those channel doesn't share data about the game state to avoid data race:
* Authentication Channel : Used by the player to authenticate, if the player isn't properly authenticated he cannot use another channel
* Babble channel : messaging channel, can be used by the connected player to communicate with other player across the server(s). A specific protocol including communication channel is used for this channel. 
Babble server is unified with the gateway one (no separation, maybe I should do it.. dunno)