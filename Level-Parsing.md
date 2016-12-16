Currently there is only one supported level format - `.txt`. The corresponding parser is `TextLevelParser`. There are two ways to set up level parsing. The recommended approach is to create an entity factory class. If you are developing a game called RocketPower, then `RocketPowerFactory` is the recommended name for that class.

```java
public class RocketPowerFactory extends EntityFactory {

    public RocketPowerFactory() {
        // '0' means ignore character '0' in the level file
        super('0');
    }
}
```

Generally, this is going to be the only class responsible for creating entities in your game. Now, imagine you have a level file called `level1.txt`, where you have a bunch of characters that represent level data. Say you use `P` for platforms. Let's create a method in the class above that will take care of platform creation.

```java
@EntityProducer('P')
public Entity newPlatform(int x, int y) {
    Entity platform = ...
    return platform;
}
```

First of all, the annotation `EntityProducer` signifies that this creation method will be called when `P` is encountered in the level data. The name of the method can be anything, however the required signature is as follows: `public Entity ANY_METHOD_NAME(int x, int y)`. The `x` and `y` values provide the coordinate in the level data, where `x` is the column and `y` is the row, as usual. Based on those values you can then set the entity position to something like `x*TILE_SIZE` and `y*TILE_SIZE`.

Finally, we just need to wire everything together.

```java
@Override
public void initGame() {
    TextLevelParser parser = new TextLevelParser(new RocketPowerFactory());
    Level level = parser.parse("levels/level1.txt");
    getGameWorld().setLevel(level);
}
```

For each character found in the text level file the parser will ask our factory to create an entity.
That's level parsing done! Sample code can be found [here](https://github.com/AlmasB/FXGL/tree/master/samples/s21levelparsing).