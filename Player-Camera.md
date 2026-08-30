# Player following camera

In order to facilitate a larger map, the camera was changed from being fixed to a tracking and following the player. Additionally the cameras has its own speed, allowing the camera to smoothly follow the player for a better gameplay experience.

The camera also works off any entity as the implementation uses the entities position, future additions can use this to follow any other entity. 

## Usage
The player entity should add `FollowingCameraComponent` to their components. Additionally for the component to work the camera has to be added to the component. If the camera is not given to the component it will not do anything.

```java
player.getComponent(FollowingCameraComponent.class).setCamera(render.getCamera);
```

To temporarily stop the camera from following the player, disable the component, and re-enable to resume following the camera
```java
player.getComponent(FollowingCameraComponent.class).setEnabled(false);

// camera is no longer following the player
// ...


player.getComponent(FollowingCameraComponent.class).setEnabled(true);

// camera resumes following the player
// ...
```

## Implementation details
Every update, the component takes the attached entities position, calculates how much to move based on its speed, then sets the camera's (provided by the renderer) position which the render updates for the user to see on screen.

### UML diagram:
...
