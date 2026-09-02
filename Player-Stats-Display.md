PlayerStatsDisplay is a UI component attached to the player's UI entity. It renders the player's live combat stats: health (as both a bar and a label), max health, strength (base attack), movement speed, attack speed, and equipped strength-charm count. It keeps them in sync by listening for update events fired from CombatStatsComponent and the inventory's charm events.

## Usage Example
How to use: 

```java
// Attach to a UI entity alongside the components it reads from
Entity playerUI = new Entity()
    .addComponent(new PlayerStatsDisplay());

// PlayerStatsDisplay expects the entity (or a linked entity) to already have:
// a CombatStatsComponent (for health, maxHealth, baseAttack, movementSpeed, attackSpeed)
// and an InventoryComponent (for charm count)

// Elsewhere, when combat stats change...
combatStats.setHealth(80);       // fires "updateHealth" event which update healthLabel and healthBar 
combatStats.setBaseAttack(25);   // fires "updateBaseAttack" update strengthLabel 
combatStats.setMaxHealth(150);   // fires "updateMaxHealth"update healthBar range 

// When a charm is added/removed from inventory...
inventory.addCharm(charm);       // fires "charmAdded" then update charmCountLabel
```

## Testing
Manual Testing:

1. Start the game with the player at full health: confirm the health bar and "Health: X / Y" label both display correctly on load.
<img width="377" height="278" alt="image" src="https://github.com/user-attachments/assets/ca5d6c95-4151-4700-ae03-3e43c197f15e" />

2. When enemy attack or damage the player: confirm the health bar animates down smoothly and the label updates.
3. When player pick up a strength charm on enemy death, 'E' key press confirms "Strength Charms: N" increments and "Strength: S" increments (starts at 10 when initially loaded.
4. Change base attack, movement speed, and attack speed using player.json for now, confirm each corresponding label updates independently without affecting the others.
