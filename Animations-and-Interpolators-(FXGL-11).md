## Using AnimationBuilder (Example scale animation)

```
Entity e = ...
FXGL.animationBuilder()

        // interpolator drives the animation rate
        .interpolator(Interpolators.ELASTIC.EASE_OUT())

        // common configurations
        .onCycleFinished(() -> System.out.println("Cycle finished"))
        .onFinished(() -> System.out.println("Anim finished"))
        .duration(Duration.seconds(1))
        .repeat(5)
        .scale(e)
        .origin(new Point2D(40, 40))
        .from(new Point2D(1, 1))
        .to(new Point2D(2, 2))
        .buildAndPlay();
```