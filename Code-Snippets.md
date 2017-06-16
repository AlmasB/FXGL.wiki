This page contains various useful code snippets. Note that if you are calling `FXGL.` methods within your `GameApplication` class, then in most cases `FXGL.` can be omitted (`getAssetLoader()` instead of `FXGL.getAssetLoader()`).

## Scrolling background image

```java
Texture texture = FXGL.getAssetLoader().loadTexture("background.png");
ScrollingBackgroundView bg = new ScrollingBackgroundView(texture, Orientation.HORIZONTAL);

getGameScene().addGameView(bg);
```

## Looping background music

```java
Music music = FXGL.getAssetLoader().loadMusic("music.mp3");
music.setCycleCount(Integer.MAX_VALUE);

FXGL.getAudioPlayer().playMusic(music);
```

## Passing references around in your game

Say you have an A* grid object in your MyApp that you want to access from some AIControl. Have a public accessor to return your grid object in MyApp:

`public AStarGrid getGrid() {}`

Then, in AIControl, you can obtain the reference to your app and typecast it to your app type:
```java
MyApp app = (MyApp) FXGL.getApp();
app.getGrid() ... // do stuff with the grid
```

## Listening for entity events

You can listen for entity added / removed events directly from the entity itself.
This might be convenient for setting up simple callbacks.

```java
Entity e = ...

// will be called when entity is actually added to the world
e.setOnActive(() -> ...);

// will be called when entity is actually removed from the world
e.setOnNotActive(() -> ...); 
```

## Adding mouse event handlers

An entity view is a JavaFX node and that's everything you need to know to get going.
```java
Entity e = ...
e.getComponentOptional(MainViewComponent.class).ifPresent(viewComponent -> {
    EntityView view = viewComponent.getView();
    view.setOnMouseClicked(e -> ...);
});
```

## Rebinding system actions

You can rebind the screenshot action (or any other) to your own trigger.
In `initInput()`:
```java
getInput().rebind(getInput().getActionByName("Screenshot"), KeyCode.F11);
```