# Item
Throughout the game, the player may obtain different types of items that may do different things. Hence the `Item` class is setup in a way where any implementation of the `Item` class will be able to be 
- spawned into the game with `ItemFactory`
- interact with `e` key
- rendered in UI components

# Usage
The core of the item system is the `Item` abstract class, This is what the other system should see when working with items.

## Creating a new item type
To create a new item type extend the abstract `Item` class and write the implementation behavior for `pickUp` and `drop`. Specific subtypes of items should also define its name, description and texture.

> [!NOTE]
> The texture must be provided and loaded for the item to be used in `ItemFactory`.

Inside `pickUp`, the player will be provided from `ItemPickupComponent` which then your implementation can interact with the players components

```java
@Override
public void pickUp(Entity player) {
    // Puts this item instance into the Inventory
    player.getComponent(InventoryComponent.class).addItem(this);
    // ...
}
```

## Spawning your item into the game
Once you have a concrete item implementation it can be passed into `ItemFactory`, and added to a enemy drop or have a room spawn it.
The item entity will use the texture field in `Item.getTexture()` as the texture to render the item as.
```java
Entity weaponDrop = ItemFactory.createItem(new WeaponItem());
```

# UML
```mermaid
classDiagram
    ItemComponent "1" *-- "1" Item
    PlayerEntity "1" *-- "1" ItemPickupComponent
    ItemEntity "*" *-- "*" ItemComponent

    PlayerEntity *-- InventoryComponent
    InventoryComponent "1" *-- "0..*" Item
    ItemPickupComponent <-- ItemComponent
    Item --> PlayerEntity : calls player's component
    ItemFactory --> ItemEntity : creates
    Item --> ItemFactory : uses texture to draw, stores in ItemComponent
    ItemPickupComponent --> Item : calls pickUp() with attached entity

    note for Item "Name,Desc,Textures are used for UI"

    class Item {
        <<abstract>>
        - String name
        - String description
        - String texture
        + pickUp(Entity player)*
        + drop(Entity player)*
    }

    class ItemComponent {
        - Item item
        + getItem() Item
    }

    class ItemFactory {
        + createItem(Item) Entity$
    }

    class ItemPickupComponent {
        - onItemPickup()
    }
```

- Not all fields are included
- ItemEntity and PlayerEntity are just the `Entity` type and only the relevant components are shown.