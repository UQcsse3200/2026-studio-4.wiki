Component used to store information related to combat such as health, attack, movementSpeed and attackSpeed. Any entities which engages it's combat should have an instance of this class registered. This class can be extended for more specific combat needs.

### Fields:
- `health` : current health, minimum bound 0
- `baseAttack` : base attack damage
- `movementSpeed` : movement speed (in Sprint 1 only used by player using overloaded constructor)
- `attackSpeed` : attack Speed multiplier (for attack cooldown, currently related to player only)

### Constructors:
- `CombatStatsComponent(int health, int baseAttack)` : used by enemies; movementSpeed/attackSpeed default to 0
- `CombatStatsComponent(int health, int baseAttack, float movementSpeed, float attackSpeed)` : used by the player

### Methods:
getter and setter methods for all fields. 
Additional methods:
- `isDead` : return true if health = 0.
- Add more health, movementSpeed and attackSpeed methods: can be used to increase current health by items/charms. E.g `addHealth(20)` if player current health is 70, increases it to 90 
- `hit(CombatStatComponent attacker)` : applies attacker's baseAttack as damage to the entity calling this event. E.g `enemyStat.hit(playerStat)`  reduces enemy's health by player's current base attack.

### Events Triggered: 
- setHealth method has an event triggered called  `updateHealth` which is fired when health field changes.

---
### Example Usage:
```java
// Enemy without movementSpeed/attackSpeed needed
Entity enemy = new Entity()
    .addComponent(new CombatStatsComponent(50, 10));

// Player has now movementSpeed and attackSpeed
Entity player = new Entity()
    .addComponent(new CombatStatsComponent(
        stats.health, stats.baseAttack, stats.movementSpeed, stats.attackSpeed));

// Reading/modifying stats (e.g. a charm boosting movement speed)
CombatStatsComponent playerStats = player.getComponent(CombatStatsComponent.class);
playerStats.addMovementSpeed(1.5f); // e.g. speed charm buff

// Applying damage from an attacker
enemyStats.hit(playerStats); // reduces enemy health by player's baseAttack
```

### UML Diagram
```mermaid
classDiagram
    class Component {
        <abstract>
    }

    class CombatStatsComponent {
        -int health
        -int maxHealth
        -int baseAttack
        -float movementSpeed
        -float attackSpeed
        +CombatStatsComponent(health, baseAttack)
        +CombatStatsComponent(health, baseAttack, movementSpeed, attackSpeed)
        +isDead() Boolean
        +getHealth() int
        +setHealth(health) void
        +addHealth(health) void
        +getMaxHealth() int
        +setMaxHealth(maxHealth) void
        +getBaseAttack() int
        +setBaseAttack(attack) void
        +getMovementSpeed() float
        +setMovementSpeed(newSpeed) void
        +addMovementSpeed(speed) void
        +getAttackSpeed() float
        +setAttackSpeed(newSpeed) void
        +addAttackSpeed(speed) void
        +takeDamage(damage) void
        +hit(attacker) void
    }

    Component <|-- CombatStatsComponent
```