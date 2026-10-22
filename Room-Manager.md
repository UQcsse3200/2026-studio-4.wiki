# Room Manager
> [!NOTE]
> This class was deprecated and removed in favour of a more cleaner approach. See [Room System](Game-Room-System)

The `RoomManager` class is the main entry point to rooms and acts as a director for the main game. The main gameplay loop will be coordinated by this class. The `RoomManager` will handle creating room entities and provide api's for switching to different rooms.

## Usage
A `RoomManager` class is to be created with a game screen. The player must not be registered before passing into `RoomManager`. After everything is setup, At the very end of the game screen creation call `RoomManager.create()`.

Once the main gameloop begins, `RoomManager` internally will coordinate all game behavior.

```java
create() {
    // ...
    RoomManager roomManager = new RoomManager(worldConfig, player, camera);
    // ...

    roomManager.create()
}
```

# Room Entities
A major code design decision was to convert the [GameArea](Game-Area) to the ecs [entities](entities). The rationale behind this is that in our game we wish to have a series of levels (a room) the player must clear, hence we need a way to quickly make different room variants.

## Room Factory
`RoomFactory` is a static class used to create room entities.

### Usage
Room factory provides a static function for creating a room entity with components to provide basic functionality.
```
createRoom(RoomConfig room, CameraComponent camera, boolean cleared)
```
The `RoomConfig` params provides instructions for what a room has and allows the following to be declared. See [RoomConfig](RoomConfig) for usage details.
- map size
- player spawn point
- enemy spawn points
- exits

Note: room components does not directly depend on `RoomConfig` class. `createRoom` extracts the required values from `RoomConfig` for the components which lets us maintain encapsulation.

If a room is created with `cleared == true` then enemies will not be spawned.

## Room Entity Components
- RoomAssetsComponent
- GameAreaDisplay
- TerrainComponent
- WallComponent
- FollowingCameraComponent
- ObstacleComponent
- ExitComponent
- EnemyManagerComponent

# UML
<img width="742" height="592" alt="image" src="https://github.com/user-attachments/assets/00a8a9e0-02f9-4621-87dc-10f61a4eafee" />

todo
- [ ] Add outside dependencies to diagram
- [ ] Fill out class fields

