We keep the JavaFX convention to append `App` after the class containing `main()`.
So if your game name is "MyGame" then the class that has `main()` should be called `MyGameApp`.

## Entity Types

Most games will have different types of entities, e.g. player, bullet, enemy, etc.
The type is likely to be an enum, so it might look like this:

```java
public enum EntityType {
    PLAYER, BULLET, ENEMY
}
```

Instead of `EntityType` you can also put `MyGameNameType` depending on what suits you better.
For example, for a Space Invaders clone I used `SpaceInvadersType` name for the enum.

## Entity Factory

It is recommended that you have a single class responsible for creating entities in your game.
Such class is called an entity factory.
To be consistent, you can name your factory `MyGameNameFactory`.

## Game Config

TODO