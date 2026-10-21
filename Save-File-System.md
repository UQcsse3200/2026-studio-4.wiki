# Save File System

## Overview

The game stores each run in a numbered local save slot. Save data includes player progress, checkpoint information, inventory, upgrades, selected weapon, cleared rooms and dungeons and play time.
Note:- When loads the player spawn in the saved room with the enemies again with their full health, he can only save cleared rooms progress.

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
- cleared dungeons

## Saving During Exit

When the player presses **Exit**, `MainGameExitDisplay` displays three options:

- **Save and exit**
- **Delete save and exit**
- **Cancel**

### Save and Exit

The game returns to the main menu. During `MainGameScreen.dispose()`, the current run is captured and saved.
<html>
<body>
<!--StartFragment--><p><span>The save process captures the game state with </span><code dir="ltr">GameSaveMapper</code><span>, writes it with </span><code dir="ltr">FileLoader.save(...)</code><span>, and creates a preview image.</span></p><h3><span>Delete Save and Exit</span></h3><p><span>This option deletes the current save and preview:</span></p><pre dir="ltr"><code>public void deleteSaveAndExit() {
  saveOnDispose = false;
  runSaved = true;

  FileLoader.deleteSaveSlot(saveSlot);
  game.setScreen(ScreenType.MAIN_MENU);
}</code></pre><p><code dir="ltr">saveOnDispose</code><span> prevents the normal disposal process from recreating the deleted save.</span></p><h3><span>Cancel</span></h3><p><span>The dialog closes and the player continues playing.</span></p><h2><span>Loading Saves</span></h2><p><code dir="ltr">LoadGameScreen</code><span> loads the selected slot with:</span></p><pre dir="ltr"><code>GameSaveData save = FileLoader.load(slot);</code></pre><p><span>A valid save restores the player's statistics, inventory, charms, weapon upgrades, selected weapon, checkpoint, resume position and play time.</span></p><p><span>Empty slots start a new run. Unreadable saves can be deleted from the load screen.</span></p><h2><span>Main Classes</span></h2><div><div><div>
Class | Responsibility
-- | --
GameSaveData | Stores save data
GameSaveMapper | Converts game state to and from save data
FileLoader | Reads, writes and deletes save files
LoadGameScreen | Displays save slots and loads saves
MainGameScreen | Saves the current run during disposal
MainGameExitDisplay | Displays save and delete exit choices
RunSaveAdapter  |  Captures and restores player and run-level state
RunSaveState  |  Tracks the current room ID for saving
</div></div></div><pre dir="ltr"><code></code></pre><!--EndFragment-->
</body>
</html>



```mermaid
classDiagram
    class GameSaveData {
        +int version
        +float playTimeSeconds
        +Map dungeonTimesSeconds
        +ResumePosition resumePosition
        +PlayerData playerData
        +List unlockedAchievements
        +Map achievementProgress
    }

    class ResumePosition {
        +String roomId
        +float x
        +float y
    }

    class PlayerData {
        +int health
        +int gold
        +Map inventory
        +List charms
        +List consumableSlots
        +List upgradedWeapons
        +String selectedWeapon
    }

    class GameSaveMapper {
        +capture(player) GameSaveData
        +restore(player, save)
        +restore(player, save, atCheckpoint)
        +restoreAchievements(save)
    }

    class FileLoader {
        +save(saveData, slot)
        +load(slot) GameSaveData
        +saveExists(slot) boolean
        +savePreview(slot)
        +getSavePreview(slot)
        +deleteSaveSlot(slot)
        +getNextSaveSlot() int
    }

    class LocalSaveFiles {
        +save_slot_N.json
        +save_slot_N_preview.png
    }

    GameSaveData *-- ResumePosition
    GameSaveData *-- PlayerData
    GameSaveMapper ..> GameSaveData : captures/restores
    FileLoader ..> GameSaveData : serializes JSON
    FileLoader ..> LocalSaveFiles : reads/writes/deletes
```

## Save-file system — sequence diagram

```mermaid
sequenceDiagram
    actor Player
    participant Menu as MainMenuActions
    participant Game as GdxGame
    participant Main as MainGameScreen
    participant Mapper as GameSaveMapper
    participant Files as FileLoader
    participant Disk as Local save files

    rect rgba(32, 42, 54, 0.25)
        Note over Player,Disk: Starting a new run and saving
        Player->>Menu: Click Start
        Menu->>Files: getNextSaveSlot()
        Files-->>Menu: First empty slot (or slot 1 if all are occupied)
        Menu->>Game: startGame(null, slot)
        Game->>Main: Create gameplay screen

        Note over Main: When the screen is disposed and saving is enabled
        Main->>Mapper: capture(player)
        Mapper-->>Main: GameSaveData
        Main->>Files: save(saveData, slot)
        Files->>Disk: Write save_slot_N.json
        Main->>Files: savePreview(slot)
        Files->>Disk: Write save_slot_N_preview.png
    end

    rect rgba(36, 46, 43, 0.2)
        Note over Player,Disk: Loading an existing save
        Player->>Game: Open Load Game screen
        Game->>Files: saveExists(slot)
        Files-->>Game: Exists
        Game->>Files: load(slot)
        Files->>Disk: Read save_slot_N.json
        Disk-->>Files: JSON save data
        Files-->>Game: GameSaveData or null
        Note over Game: Load screen checks version and required save fields
        Game->>Mapper: restore(player, saveData)
        Mapper-->>Game: Player state restored
        Game->>Main: Start gameplay in selected slot
    end

    rect rgba(48, 42, 35, 0.15)
        Note over Player,Disk: Deleting a save
        Player->>Files: Confirm delete slot
        Files->>Disk: Delete save_slot_N.json
        Files->>Disk: Delete save_slot_N_preview.png
        Files-->>Player: Slot is empty
    end
```
## Save-file system — state diagram

```mermaid
stateDiagram-v2
    [*] --> Empty

    Empty --> Saved: Save data written
    Saved --> Saved: Load valid save / file stays on disk
    Saved --> Saved: Save current run / overwrite slot

    Saved --> Invalid: File is corrupt or unsupported
    Invalid --> Invalid: Load attempted / cannot restore
    Invalid --> Empty: Delete slot

    Saved --> Empty: Delete slot

    note right of Saved
        Contains save_slot_N.json.
        A preview PNG may also exist.
    end note

    note right of Invalid
        The file exists, but cannot be used
        as a valid save.
    end note
```

**Notes:** Save files are stored per slot as JSON, with an optional PNG preview. Gameplay saves when the screen is disposed while saving is enabled. A completed run disables that autosave, so its existing slot data is left unchanged.