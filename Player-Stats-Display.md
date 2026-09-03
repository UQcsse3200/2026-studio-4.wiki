PlayerStatsDisplay is a UI component attached to the player's UI entity. It renders the player's live combat stats: health (as both a bar and a label), max health, strength (base attack), movement speed, attack speed, and equipped strength-charm count. It keeps them in sync by listening for update events fired from CombatStatsComponent and the inventory's charm events.

## Strength Charm behaviour

Strength and Strength Charm count are related but intentionally not one-to-one. The first held Strength Charm adds 10 to `baseAttack` (displayed as Strength), so the default value changes from 10 to 20. Additional copies still increase `Strength Charms: N`, but the +10 bonus does not stack and Strength remains 20. The bonus remains while at least one Strength Charm is held and is removed only when the final copy is removed.

This non-stacking behaviour is implemented by `CharmEffectComponent` and covered by its automated tests. It prevents duplicate copies from repeatedly increasing base attack while leaving room for progression through different or stronger Charm types. If the game design later requires duplicate Charms to stack, the implementation and tests must be updated together.

For the complete item flow and evidence, see [Item Drop, Pickup and Strength Charm — Sprint 1](https://github.com/UQcsse3200/2026-studio-4/wiki/Item-Drop,-Pickup-and-Strength-Charm-%E2%80%94-Sprint-1).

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

<img width="277" height="219" alt="image" src="https://github.com/user-attachments/assets/e38d7ab2-9d80-40c6-b6e0-b84e23256e7c" />


3. When the player picks up the first Strength Charm after an enemy dies and presses 'E', confirm that "Strength Charms" changes from 0 to 1 and "Strength" changes from 10 to 20. Pick up another Strength Charm and confirm that the count increases again while Strength remains 20, demonstrating the intentional non-stacking behaviour.
<img width="279" height="190" alt="image" src="https://github.com/user-attachments/assets/92d3584c-4614-4a40-aa92-8af78c1729de" />
<img width="216" height="158" alt="image" src="https://github.com/user-attachments/assets/2b13dac1-06d4-43d3-b6b3-6a81971514b9" />
<img width="378" height="251" alt="image" src="https://github.com/user-attachments/assets/82c20352-c079-44b3-a69e-314a825dbc08" />

4. Change base attack, movement speed, and attack speed using player.json for now, confirm each corresponding label updates independently without affecting the others.
