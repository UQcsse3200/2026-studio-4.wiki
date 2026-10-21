# Win Screen

## Overview

The win screen is shown when a run is won. It displays a looping victory animation with the title "YOU WIN!", plays looping win music and lets the player return to the main menu.

A won run is not saved as a resumable save.

## Triggering the Win Screen

There are two ways to request the win screen. Both trigger the same event on the player entity:

```java
player.getEvents().trigger("winScreenRequested");
```

| Trigger | Source |
|---|---|
| Final boss ending dialogue | `FinalBossEndingDialogueComponent` triggers the event after the player advances past the last dialogue line. |
| Debug shortcut `Ctrl + Shift + W` | `KeyboardPlayerInputComponent` triggers the event when `W` is pressed with both Ctrl and Shift held. The press does not move the player. |

## Processing the Win Request

`MainGameScreen` listens for `winScreenRequested` on the player and sets the `winScreenRequested` flag. It does not change screens inside the listener.

On the next `render()`, after the world and entities have updated, it starts the transition once:

```java
if (winScreenRequested && !winTransitionStarted) {
  winTransitionStarted = true;
  scheduleWinScreen();
}
```

`winTransitionStarted` makes the transition run once, even if the event fires more than once.

`scheduleWinScreen()` does the following:

1. Stops the run timer with `runTimer.stopRun()`.
2. Sets `saveOnDispose = false` and `runSaved = true`, so disposing the screen does not write a save.
3. Schedules the screen change through the entity service:

```java
ServiceLocator.getEntityService().schedule(() -> game.setScreen(ScreenType.WIN_SCREEN));
```

Deferring the change this way means the game screen is not disposed while the dialogue or key input that triggered it is still being processed.

## Changing Screens

`GdxGame.setScreen(WIN_SCREEN)` disposes `MainGameScreen`, then creates a new `WinScreen`. Because saving is disabled, the dispose does not write a save slot or preview. It still records the run time in `GameProgress`.

## Win Screen Contents

`WinScreen`:

- Registers its own input, resource, entity and render services
- Plays `sounds/win_music.mp3` on a loop
- Decodes `images/win_dance.gif` into one texture per frame
- Shows the `YOU WIN!` title over the animation
- Provides a **Main Menu** button

### GIF Animation

The GIF is decoded once when the screen is created. Each frame is composed onto a full-size canvas, following the GIF's disposal methods (`restoreToBackgroundColor` and `restoreToPrevious`), then stored as a texture with its delay. The minimum frame delay is 2 centiseconds. `render(delta)` advances the animation by the elapsed time and loops back to the first frame after the last.

If the GIF cannot be loaded, the screen throws an `IllegalStateException` and frees any textures it already created.

## Returning to the Main Menu

The Main Menu button calls:

```java
game.setScreen(GdxGame.ScreenType.MAIN_MENU);
```

Leaving the screen runs `WinScreen.dispose()`, which stops and disposes the music, all GIF frame textures, the renderer and the screen's services, then clears the `ServiceLocator`.

## Main Classes

| Class | Responsibility |
|---|---|
| `FinalBossEndingDialogueComponent` | Displays the final dialogue and triggers the win event |
| `KeyboardPlayerInputComponent` | Triggers the win event from the `Ctrl + Shift + W` debug shortcut |
| `MainGameScreen` | Receives the win event, stops the run timer, disables saving and schedules the screen change |
| `GdxGame` | Disposes the current screen and creates the `WIN_SCREEN` screen |
| `WinScreen` | Displays the victory animation and music and handles the return to the main menu |

## Sequence Diagram

```mermaid
sequenceDiagram
    actor Player
    participant Input as Dialogue / Keyboard input
    participant Main as MainGameScreen
    participant Game as GdxGame
    participant Win as WinScreen

    Input->>Main: winScreenRequested (on player)
    Main->>Main: set winScreenRequested flag
    Note over Main: next render(), once only
    Main->>Main: stop run timer
    Main->>Main: disable saveOnDispose
    Main->>Game: schedule WIN_SCREEN transition
    Game->>Main: dispose current screen
    Note over Main: Completed run is not saved as resumable
    Game->>Win: create WinScreen
    Win->>Win: load GIF frames and play looping music
    Win-->>Player: display animated victory screen

    Player->>Win: click Main Menu
    Win->>Game: setScreen(MAIN_MENU)
```