# Minimap Component

## UML Diagram
```mermain
classDiagram
    PlayerEntity "1" *-- "0..1" Minimap
    Minimap "1" *-- "3" Table
    Table  *-- "0..*" Actor
    RoomManager *-- PlayerEntity : attaches minimap to player
    RoomManager --> Minimap : "constructs minimap for player"
    Minimap --> EventManager
    PlayerEntity *-- EventManager
    RoomManager --> EventManager : coordinates room change events

    class Minimap {
        - String startingRoomId
        - RoomConfig currentRoom
        - Set~String~ clearedRooms
        - ShapeRenderer
        - Table left
        - Table right
        - Table center
        + void onRoomChanged(RoomConfig room)
        - void rebuild()
        - Table buildRoom()
    }

    class Table {
        - List~Actor~ Children
        + void clearChildren()
    }


    Actor <|-- ShapeActor
    Actor <|-- Image

    class Actor {
        <<abstract>>
    }

    class ShapeActor {
        - ShapeRenderer shape
    }
```