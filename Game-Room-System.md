This page details all the components that go into creating the dungeon rooms inside the game.

# Room Selector
This class owns the current room entity and the player. 
## Usage
To instantiate the `RoomSelector` needs the player entity and the `CameraComponent`.
Then to start the game call `RoomSelector.start()` which will register the player and the first room for the game to begin
```java
roomSelector = new RoomSelector(player, camera);
// ... other setup
roomSelector.start();
```
After start is called all the game logic will be handled internally inside of the rooms.

### Requesting a room switch
To switch a room once the game has started, you are only able to do so inside the room entity via it's event. 
A public string constant should be used as the event name then provide it an ExitConfig which will declare the details of the next room and where to spawn the player.
```java
// Inside a component attached to a room entity
entity.getEvents.trigger(RoomSelector.SWITCH_ROOM, exitConfig)
```

### Notification events
Events triggered by the `RoomSelector` to the room entity
| Event | Trigger condition | Params | 
| --- | --- | --- |
| ROOM_SWITCHED_EVENT | Triggered on the new room switched into | `RoomConfig oldConfig, RoomConfig newConfig` |

## How it works internally
The RoomSelector should only do one thing which is switch the current room. 
To do this it will perform the following steps which it does in `setRoom()`:
1. dispose the old room (if there is one)
2. register the new room to the entity service
3. move the player to it spawn in the new room
4. reset the camera
5. set up any events to the new room
6. Notify the new room of the switch.

Once the game has started a room switch can be request by the current room entity by triggering a "SwitchRoom" event. The event takes in an `ExitConfig` which the `RoomSelector` will give to the `RoomLoader` to create a room entity and spawn location and perform the room switch. Upon the "SwitchRoom" event being triggered RoomSelector will use the entity service to schedule the switching to be run on the next update() to avoid performing the switch during physic events.

### Legacy interact system.
Part of removing/refactoring the room system was removing it's responsibility of handling the interacting with NPC and the doors in the rooms. The implemented fix for refactoring this part was to have the `RoomSelector` propagate the interact events received by the player into the room entity. The relevant components will handle the logic that was previously done by the `RoomManager`, which leads to better code organisation.

This is currently implemented for the Doors which propogates player interact events to `ExitComponent`. And the NPC's which propogates player interact events to `FriendlyNPCManagerComponent`

# Room Loader
The `RoomLoader` follows the facade design pattern and is currently only used by the RoomSelector. It's responsibility is to abstract away the need for the RoomSelector to also manage the `WorldConfig` and `RoomFactory` to build new room entities. 

## Usage
The `RoomLoader` requires a reference to the CameraComponent due to the `RoomFactory` needing the camera to build the terrain. If the `RoomLoader` is instantiated without a `WorldConfig` it will load one from the default path (configs/rooms.json).
The `RoomLoader` has two main functions `getRoom()` and `getSpawnPoint()` with a few different overloads. It also has two specific functions for getting the starting room and the starting spawn.

```java
public Entity getStartingRoom();
public Entity getRoom(String roomId, boolean cleared);
public Entity getRoom(ExitConfig exit, boolean cleared);
public Entity getRoom(ExitConfig exit); // Uses the room clear service to determine if cleared.

public GridPoint2 getStartingSpawn();
public GridPoint2 getSpawnPoint(ExitConfig exit);
```

