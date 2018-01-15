This page covers how high-level rendering is done in FXGL (technically in JavaFX since we use it as the graphics framework). You can also read [this](http://docs.oracle.com/javase/8/javafx/get-started-tutorial/jfx-architecture.htm#A1106328) for in-depth coverage of the JavaFX architecture, including the graphics aspect.
When it comes to graphics in general, there are two types of API: [retained and immediate](https://msdn.microsoft.com/en-us/library/windows/desktop/ff684178(v=vs.85).aspx). 

## Scene Graph (Retained Mode)

This is the preferred way to display your game.
In order to display an entity, you need to configure and attach its view.
This is done via `ViewComponent`, as follows:

```java
// this can be any JavaFX node or some custom graphics
Node node = ...

ViewComponent viewComponent = new ViewComponent();
viewComponent.setView(node);
```

Most of the time you want to use an image as the view.
There is a `Texture` class which allows you to do just that, besides it's also a JavaFX node:

```java
Node node = FXGL.getAssetLoader().loadTexture("player.png");
// same as above
```

For convenience there is also `setTexture()`:

```java
viewComponent.setTexture("player.png");
```

It does the same as above, but simplifies the code.
Then, you just attach `ViewComponent` to an entity:

```java
entity.addComponent(viewComponent);
```

Alternatively, `Entities` class contains some static methods to make entity building easier, including setting the view:

```java
Entity entity = Entities.builder()
                       .viewFromTexture("player.png")
                       .build();
```

Finally, add the entity to the game world:

```java
getGameWorld().addEntity(entity);
```

This will automatically make the game scene to pick up the view and show it in the game view.

#### Scene Graph - Game View

The game view is where your world is displayed.
The coordinates in the game view can extend beyond the visible viewport, as your player moves (assuming the viewport is bound to the player), other parts of the world will become visible.
Although most of the scene and game view will consist of entities, it is possible to add a view that is not associated with any entity:

```java
Node node = ...

// you can position the node using layout or translate methods (as you normally would in JavaFX)
node.setLayoutX(100);
node.setLayoutY(100);

// OR

node.setTranslateX(100);
node.setTranslateY(100);

EntityView view = new EntityView(node);

getGameScene().addGameView(view);
```

#### Scene Graph - UI View

This view is where your HUD and various UI elements are located.
The view is fixed in the visible viewport and its coordinate system is always within `0,0` to `width,height`.
This means that while the player can move around freely in the world, the UI stays fixed in one place.
Having fixed coordinates also simplifies designing and positioning UI elements.
To add a node into the UI layer you call a method similar to above:

```java
Node node = ...

// again, position the node using setLayout / setTranslate methods

getGameScene().addUINode(node);
```

**Note:** Most of the FXGL API is symmetric, i.e. where there is an `add`, you can also expect a `remove`. So to remove a UI node, you call `removeUINode(node)`.

## Graphics Context (Immediate Mode (almost))

If you've tried running some FXGL examples, or just skimmed through code, you have probably noticed that there is no explicit `render()` to override in order to provide your own rendering routines. The reason for this is partially because FXGL is meant to be very high-level in its API and hide most of the low-level code behind the engine curtains. The _actual_ reason is the fact that JavaFX only gives access to retained graphics mode, meaning we don't get to draw objects ourselves but rather say _what_ to draw. However, there is a `GraphicsContext` object we can use to imitate the drawing if there is a need for that. It can be obtained by the following call:

```java
@Override
protected void onUpdate(double tpf) {
    GraphicsContext g = getGameScene().getGraphicsContext();
    // draw manually on g
}
```

You can then draw on `g` as if you are drawing directly to screen (no you are not).
The graphics context is placed on top of all elements present in the game view.
Therefore, anything you draw with it will be drawn on top of existing game views.

**Note:** you should use `GraphicsContext` only if your game requires more performance and / or you have many entities to display, otherwise use the scene graph.

## Viewport

Viewport in FXGL takes on the responsibility of a camera.
You can obtain the reference to the viewport as follows:

```
Viewport viewport = getGameScene().getViewport();
```

You can change the `x` and `y` values of the viewport manually by calling:

```
viewport.setX(...);
viewport.setY(...);
```

One of the most useful functions is to bind the viewport to follow an entity:

```
Entity player = ...;

// distX and distY is how far the viewport origin should be from the entity
viewport.bindToEntity(player, distX, distY);
```

As the viewport follows the player, it may go off the level bounds.
You can set the bounds to how far the viewport can "wander off":

```
viewport.setBounds(minX, minY, maxX, maxY);
```