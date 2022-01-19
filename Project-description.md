<!-- ############################################################################# -->
<!--                                Header                                         -->
<!-- ############################################################################# -->

<table align="center"><tr><td align="center" width="9999">

# About the Goblins Tactics project

*System description*

</td></tr>

</table>

<!-- ############################################################################# -->
<!--                                  Body                                         -->
<!-- ############################################################################# -->

This document describes the relative features related to the Goblins Tactics Project, and not only **this** service (if your looking for more technical information about this service go to [service architecture](https://github.com/brunolcarli/Goblins-Server/wiki/Service-Architecture) page)


This is an open source project that aims to develop a full Massive Multiplayer Online digital game from scratch. The project will have a backend server for storing data and control all main logic and processing returning the information to all possible multiple clients that are connected. The client receive data and update the display frames dor the user. The client accept a text command that will be sent to server to process and distribute again the results and so on.

## Quick Index

- [Game mechanics]() `to do`
- [Characters]() `to do`
- [Skills]() `to do`
- [Map Scenarios]() `to do`
- [Items]() `to do`
- [NPCs]() `to do`


## Game Mechanics

At first instance, the game is **command based**. A text command should be sent from the client interface to the backend server. The server will then, validate and process the request, which could (or not) operate (read, update, delete, insert) over the database and may need to broadcast the updates to all clients, so they can update the frames. A simple view of this general mechanic may be ilustrated by the following use case:

![UC_broadcast](https://i.ibb.co/m0w1XxD/gb-broadcast.png)

The prototyped commands are splitted in:

- **chat command**:
    + Commands that target a message sending, either to a specific player or to a all connected players;

- **move command**:
    + Move the user location on the map scenario, based on a linear location (X, Y). At first instance the movement is fixed (up, down, right and left) with a **48x48** pixel range and **may** be improved by an movement range attribute.

- **action command**:
    + This is a "main" action command, which allows to view and use habilities (skills)  or items aavailable on the character. The use allows to cast a skill on a available range and apply some damage and/or area of effect to all characters in range.

![UC_commands](https://i.ibb.co/vvtj0xZ/gb-commands.png)

## Characters

`To do`

*List and describe all characters available for using, its attributes, special and unique features, sprites, story and everything that cover the uniqueness of the available characters**.

## Skills

 `to do`

*List and describe all skills available for using, its attributes, special and unique features, sprites and everything that cover the uniqueness of the available skills**.


## Map Scenarios

 `to do`

*List and describe all map scenarios available for using, its attributes, special and unique features, sprites and everything that cover the uniqueness of the available maps**.


## Items

 `to do`

*List and describe all items available for using, its attributes, special and unique features, sprites and everything that cover the uniqueness of the available items**.

## NPCs

 `to do`

*List and describe all non playable characters available for using, its attributes, special and unique features, sprites and everything that cover the uniqueness of the available NPCs**.



**Section in development progress**

<!-- ############################################################################# -->
<!--                                  Footer                                       -->
<!-- ############################################################################# -->

<table align="center"><tr><td align="center" width="9999">

*2021 - Goblins MMO Project*

</td></tr>

</table>