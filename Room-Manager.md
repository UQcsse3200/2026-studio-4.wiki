# Room Manager
The `RoomManager` class is the main entry point to rooms and acts as a director for the main game. The main gameplay loop will be coordinated by this class. The `RoomManager` will handle creating room entities and provide api's for switching to different rooms.

# Room Entities
A major code design decision was to convert the [GameArea](Game-Area) to the ecs [entities](entities). The rationale behind this is that in our game we wish to have a series of levels (a room) the player must clear, hence we need a way to quickly make different room variants.

# Usage
The `RoomManager` 
