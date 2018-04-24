## Custom Menus

FXGL uses the factory pattern to deal with menu objects.
To provide your own menu implementation, there are two things of note:

1. Create your menu class that extends `FXGLMenu`
2. Create your factory class that extend `SceneFactory`

### Menu class

See [FXGLDefaultMenu](https://github.com/AlmasB/FXGL/blob/master/fxgl-base/src/main/java/com/almasb/fxgl/scene/menu/FXGLDefaultMenu.java) for sample code.

```
public class MyMenu extends FXGLMenu {
    public MyMenu (GameApplication app, MenuType type) {
        super(app, type);

        // code to customize the view of your menu
    }
}
```

### Factory class

See [this](https://github.com/AlmasB/FXGL/blob/master/fxgl-samples/src/main/java/s05uimenus/CustomMenuBackgroundSample.java) for sample code.

```
public class MySceneFactory extends SceneFactory {

        @Override
        public FXGLMenu newMainMenu(GameApplication app) {
            return ...
        }

        @Override
        public FXGLMenu newGameMenu(GameApplication app) {
            return ...
        }
}
```