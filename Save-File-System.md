# Save File System

## Overview

The game stores each run in a numbered local save slot. Save data includes player progress, checkpoint information, inventory, upgrades, selected weapon and play time.

## Save File Structure

| File | Purpose |
| --- | --- |
| `save_slot_<n>.json` | Serialized game save data |
| `save_slot_<n>_preview.png` | Preview screenshot shown by the load screen |

`GameSaveData` stores:

- Save version
- Total play time
- Dungeon completion times
- Current checkpoint
- Resume position
- Player gold
- Inventory
- Charms
- Weapon upgrades
- Selected weapon

## Saving During Exit

When the player presses **Exit**, `MainGameExitDisplay` displays three options:

- **Save and exit**
- **Delete save and exit**
- **Cancel**

### Save and Exit

The game returns to the main menu. During `MainGameScreen.dispose()`, the current run is captured and saved.
