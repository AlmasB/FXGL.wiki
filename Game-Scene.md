This page covers how high-level rendering is done in FXGL (technically in JavaFX since we use it as the graphics framework). You can also read [this](http://docs.oracle.com/javase/8/javafx/get-started-tutorial/jfx-architecture.htm#A1106328) for in-depth coverage of the JavaFX architecture, including the graphics aspect.
When it comes to graphics in general, there are two types of API: [retained and immediate](https://msdn.microsoft.com/en-us/library/windows/desktop/ff684178(v=vs.85).aspx). 

## Scene Graph (Retained Mode)

This is the preferred way to display your game.

TODO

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

**Note:** you should use `GraphicsContext` only if your game requires more performance and / or you have many entities to display, otherwise use the scene graph.