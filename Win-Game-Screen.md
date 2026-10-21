# Win Screen

## Overview

The win screen appears after the final boss ending dialogue is completed.

It displays a victory animation, plays win music and allows the player to return to the main menu.

## Triggering the Win Screen

The final dialogue is handled by `FinalBossEndingDialogueComponent`.

Also, can be triggered using the key combo-> `Cntrl + Shift + W`

After the player advances past the final dialogue line, the component triggers:

```java
target.getEvents().trigger("winScreenRequested");
```
<html>
<body>
<!--StartFragment--><p><span>The target is the player entity.</span></p><h2><span>Processing the Win Request</span></h2><p><code dir="ltr">MainGameScreen</code><span> listens for the event and stores a request flag. After the entity update completes, it changes to the win screen:</span></p><pre dir="ltr"><code>if (winScreenRequested) {
  winScreenRequested = false;
  game.setScreen(ScreenType.WIN_SCREEN);
  return;
}</code></pre><p><span>Delaying the transition until after the entity update prevents the game screen from being disposed while dialogue input is still being processed.</span></p><h2><span>Win Screen Contents</span></h2><p><code dir="ltr">WinScreen</code><span>:</span></p><ul><li><span>Loads </span><code dir="ltr">images/win_dance.gif</code></li><li><span>Plays </span><code dir="ltr">sounds/win_music.mp3</code></li><li><span>Displays the </span><code dir="ltr">YOU WIN!</code><span> title</span></li><li><span>Loops the victory animation</span></li><li><span>Provides a </span><strong><span>Main Menu</span></strong><span> button</span></li></ul><p><span>The screen is opened with:</span></p><pre dir="ltr"><code>game.setScreen(GdxGame.ScreenType.WIN_SCREEN);</code></pre><h2><span>Returning to the Main Menu</span></h2><p><span>The Main Menu button changes the screen back to:</span></p><pre dir="ltr"><code>game.setScreen(GdxGame.ScreenType.MAIN_MENU);</code></pre><p><span>When the win screen closes, it disposes the win music, GIF textures, renderer and services.</span></p><h2><span>Main Classes</span></h2><div><div><div>

</div></div></div><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><html><head></head><body>
<div><div><div>
Class | Responsibility
-- | --
FinalBossEndingDialogueComponent | Displays final dialogue and triggers the win event
MainGameScreen | Receives the win event and changes screens
GdxGame | Creates the WIN_SCREEN screen
WinScreen | Displays the victory animation and music


</body></html><!--EndFragment-->
</body>
</html>


```mermaid
sequenceDiagram
    actor Player
    participant Main as MainGameScreen
    participant Game as GdxGame
    participant Win as WinScreen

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
