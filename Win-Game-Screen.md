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
