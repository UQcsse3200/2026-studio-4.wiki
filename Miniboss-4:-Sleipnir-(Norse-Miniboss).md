# Overview

| Horse Sprite | Health | Phase One | Phase Two Attacks|
-- | -- | -- | --
|<img width="212" height="132" alt="image" src="https://github.com/user-attachments/assets/4e0cc5ed-cce3-44a2-aeb0-d5a2331e6dbe" /> [Sleipnir Default Sprite](https://opengameart.org/content/flare-model-horse) | 250 | `PatrolTask` used to wander four corners of room & `OneAttackTask` used to attack enemy when within 2f and cooldown once outside (have the given width) | `EarthquakeAttackTask` 5f ranged attack to player twice & `StampedeTask` which takes 10 from player every rotation by circling the player from 3 | Creates a temporary mist area at the player’s position when cast.




