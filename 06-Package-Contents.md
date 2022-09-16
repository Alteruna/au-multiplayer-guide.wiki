## Prefabs

### Room Menu
The ``RoomMenu`` prefab contains a menu shows a list of all the Rooms available to the registered license and ApplicaitonID. 

To start and automatically join a new Room, click the ``Start`` button next to it.

To join a Room, click the ``Join`` button next to it.

![image](https://user-images.githubusercontent.com/62545992/172629332-9969c767-342b-46fe-8b7a-3b2d5cad17c0.png)<br><sub>Figure 6.1: Playroom Finder</sub>

Whenever you want to leave a Room, click the ``Leave`` button in the Room prefab.

<!--
### Matchmaking Menu 
The ``MatchmakingManu`` prefab contains a menu that can be used to play the game through matchmaking. This means that each User will automatically be assigned a Room which isn't currently being played. Alteruna Multiplayer will also attempt to place the User in a Room where there already are people waiting for more to join, in order to make finding and filling a Room quicker. 

![image](https://user-images.githubusercontent.com/90312525/172629907-8d9c3849-0f71-4e84-9f70-6c5644a85c86.png)

In order to use the application with Matchmaking _without_ using the example matchmaking menu, use the available matchmaking methods accessible through the Multiplayer Component.
-->

## Synchronizables
The package contains a few Synchronizables, these can be used in your game, as well as inspiration for making your own!

The Synchronizables that come with the package are:
- ``ExampleSynchronizable`` - A fully commented example of how a Synchronizable works, and how it can look. It can also be seen [here](https://github.com/Alteruna/au-multiplayer-wiki/wiki/04-Synchronizables#how-do-i-build-my-own-synchronizable)
- ``TransformSynchronizable`` - A Synchronizable that keeps transform data (position/rotaiton/scale) synchronized between all Users in the Room.
- ``RigidbodySynchronizable``/``Rigidbody2DSynchronizable`` - Synchronizables that synchronizes physics behavior between all Users in the Room.

## Utility
- ``Spawner`` - A component that can be used to spawn objects into the world for all Users in the Room at once.

<!--
## Tools
*COMING SOON*
-->