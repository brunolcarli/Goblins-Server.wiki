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

- [System architecture](https://github.com/brunolcarli/Goblins-Server/wiki/Project-description#system-architecture) `in progress`
- [Characters](https://github.com/brunolcarli/Goblins-Server/wiki/Project-description#characters) `to do`
- [Skills](https://github.com/brunolcarli/Goblins-Server/wiki/Project-description#skills) `to do`
- [Map Scenarios](https://github.com/brunolcarli/Goblins-Server/wiki/Project-description#map-scenarios) `to do`
- [Items](https://github.com/brunolcarli/Goblins-Server/wiki/Project-description#items) `to do`
- [NPCs](https://github.com/brunolcarli/Goblins-Server/wiki/Project-description#npcs) `to do`


## System Architecture

### Basic Usability

A user may sign up our log in into the system, create, delete or choose a previous created character to play. The services will be spliited into servers so players may play together or separated in differente instances.

![basic usability use case](https://i.ibb.co/DzDgGNy/Use-Case-gobal.png)

The following activity diagram below shows some more logon specification:

![logon activity](https://i.ibb.co/fFRZGCF/activity-logon.png)


### Service architecture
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

#### The grid field

The game main frame is a grid of 48x48 pixels in which the sprite (of same proportion) must be centered:

![GRID](https://i.ibb.co/zmbwpd3/gb-pixel-proportion.png)

The use of items and skills are based in two attributes: **range** and **area of effect**.

The **Range** says how many pixels (or blocks) you are allowed to reach. Supposing the character has a `range=3`, the character will reach `(48x48)*3=148px`:

![grid_range](https://i.ibb.co/vLZ4YP7/gb-pixel-grid-range.png)

The **Area of effect** is the area size in which the skill/item would be applied, this is calculated by a vector or radius operation. If a character is within the area of effect it will be affected. The area of effect must has a minimum size of a unique block (48x48px):

![AREAOFEFFECT](https://i.ibb.co/K9dnmZt/gb-pixel-grid-area-of-effect.png)

## Characters

`in progress`

*List and describe all characters available for using, its attributes, special and unique features, sprites, story and everything that cover the uniqueness of the available characters**.

### Magician

![magician](https://i.ibb.co/2gNggFq/goblin-magician.png)

| Class:    | Magician |
|-----------|----------|
| HP        | 120      |
| MP        | 200      |
| Strength  | 2        |
| Defense   | 6        |
| Magic     | 15       |
| Spirit    | 14       |
| Max Range | 1        |
| movement  | 1        |
| Luck      | 2        |

### Ranger

![Ranger](https://i.ibb.co/51b7ghr/goblin-ranger.png)

| Class:    | Ranger   |
|-----------|----------|
| HP        | 150      |
| MP        | 50       |
| Strength  | 8        |
| Defense   | 7        |
| Magic     | 2        |
| Spirit    | 2        |
| Max Range | 5        |
| Movement  | 2        |
| Luck      | 5        |

### Warrior

![Warrior](https://i.ibb.co/M2TzBHz/goblin-warrior.png)


| Class:    | Warrior  |
|-----------|----------|
| HP        | 300      |
| MP        | 50       |
| Strength  | 15       |
| Defense   | 12       |
| Magic     | 2        |
| Spirit    | 3        |
| Max Range | 1        |
| movement  | 1        |
| Luck      | 2        |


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