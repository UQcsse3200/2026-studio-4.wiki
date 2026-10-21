# Introduction
The game contains several screen which which each implement libgdx's [ScreenAdapter](https://libgdx.badlogicgames.com/ci/nightlies/docs/api/com/badlogic/gdx/Screen.html) interface. Screen are responsible for initiating important game services, loading screen resources, drawing the background and UI, rendering the entities, handling input, etc. 

Only one screen is shown at a time and `GDXGame.java` contains functionality for transitioning between screens. Screen transitions are triggered by the current screen. 

Within the base game, there are 3 screens: Main Menu Screen, Main Game Screen, and Settings Screen. The Main Menu Screen is the starting screen.

<p align="center">
<img src="https://github.com/UQdeco2800/game-engine/blob/c2f88416b6713d2c7059dcdafedd404cd2576a60/assets/wiki/Screens.PNG" width="1000">
</p>

Screens can also be split into different Game Areas which can be used to create different levels and areas. Read more [here](./Game-Areas)!

# Usage

## Add a new screen 
Create a new screen class, e.g. NewScreen.

``` Java
  public class NewScreen extends ScreenAdapter {
    ...
  }
```

Then, register the new screen in `GDXGame.java` by adding `NEW_SCREEN` to `ScreenType` and modifying `newScreen`:
``` Java
  private Screen newScreen(ScreenType screenType) {
    switch (screenType) {
      ...
      case NEW_SCREEN:
        return new NewScreen(this);
      ...
    }
  }

  public enum ScreenType {
    MAIN_MENU, MAIN_GAME, SETTINGS, NEW_SCREEN
  }
```

## Switch screen
``` Java
  private void switchScreen(GdxGame game, ScreenType screenType) {
    game.setScreen(screenType);
  }
```

## Workflow of current screens
# Game Screen Flow

```mermaid


flowchart TD
    Start([Game starts]) --> Splash[SplashScreen]
    Splash -->|Intro animation finishes| Intro[IntroScreen]
    Intro -->|Intro finishes| Menu[MainMenuScreen]

    Menu -->|Start: choose next save slot| Game[MainGameScreen]
    Menu -->|Load| Load[LoadGameScreen]
    Menu -->|Settings| Settings[SettingsScreen]
    Menu -->|Exit| Exit([Exit game])

    Load -->|Select valid save| Game
    Load -->|Select empty slot: start new game| Game
    Load -->|Back| Menu

    Settings -->|Back| Menu

    Game -->|Player dies| Death[DeathScreen]
    Game -->|Run completed| Win[WinScreen]
    Game -->|Save and exit| Menu
    Game -->|Delete save and exit| Menu

    Death -->|Load savepoint| Game
    Death -->|Main Menu| Menu

    Win -->|Main Menu| Menu

    Game -.->|Screen change disposes current screen| Lifecycle[GdxGame manages screen creation and disposal]
    Menu -.-> Lifecycle
    Load -.-> Lifecycle
    Settings -.-> Lifecycle
    Death -.-> Lifecycle
    Win -.-> Lifecycle
```