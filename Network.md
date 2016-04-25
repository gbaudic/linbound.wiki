# Network

## General information

Even if LinBound is not designed to be a real-time game, it will use UDP. Client and server would listen on port 6545 and send from port 6543. There will be a possibility to use encryption thanks to the SSL library that can be used through libcURL. All the information exchanged will go through the server which will do some rerouting or broadcasting when needed.

## Protocol messages

**PLEASE NOTE** : obviously no reverse engineering would be used to understand and implement the GunBound protocol. If LinBound really gets compatible with softnyx's service, it will be thanks to their effort to code a library. This is the main reason why the license is not GPL, which would have allowed me to reuse the code from the very similar WarMUX or Hedgewars games.

As a result, the following ideas may change and have not been taken from anywhere but my own mind^^ Please feel free to contact me if you see things that are horrible, i.e. redundant or inappropriate structures, unnecessary complexity...

## Packet description

The elementary packet used in the game would have :

* a sender
* a recipient (which could be a username or CHANNEL, SERVER, TEAM, ROOM)
* an integer code to identify the type of the message (chat text message, user information, room information, shoot coordinates...)
* a string which would have the main content.

## Identification codes

TBD