If you are unfamiliar with the term `ECS` I suggest that you have a look at [this](https://en.wikipedia.org/wiki/Entity_component_system) first. Just don't forget to come back.

In FXGL we use the [Ents](https://github.com/AlmasB/Ents) library as our foundation. The main difference between a standard ECS model and Ents is that instead of systems that work on a group of entities, we have controls that are associated with an individual entity (like in jMonkey Engine).

## Entity

Any game object that you can think of - player, coin, power-up, wall, dirt, particle, weapon, etc. - is an entity.
Similar to how any non-primitive type in Java is a subclass of `Object`, most of your game objects will be instances of `Entity` or more specialized `GameEntity`. By itself an entity is nothing but a generic object. Components and controls allow us to shape that entity to be anything we like.

## Component

From Google:
>a part or element of a larger whole, especially a part of a machine or vehicle.

This is exactly what a component is. Only in this case a component is a part of an entity.
Strictly speaking, a component is a pure data structure that includes means of modifying and querying the data.
It is very similar to how instance fields are added to the class definition:

```java
class Car {
    int moveSpeed;
    Color color;
}
```

The `Car` class contains an instance field `moveSpeed`, implying that it can move. Now imagine we also have a player character, who, too, can move. We can add `moveSpeed` to the `Player` class.
However, there are many other movable game objects.
So maybe we should use inheritance instead and have an abstract class `MovableGameObject`, or better still an interface `Movable`. That's good and all but what if we want an object that sometimes can move and sometimes cannot, e.g. a car controlled by player can move, but it cannot move by itself.
We can't just remove an interface and attach it back when we need it.
This is where components come in.
You may have heard about "composition over inheritance".
Well, it is the extreme version of that.
Components allow us to "attach" fields at runtime, how cool is that?
Consider the snippet above, re-written with components.

```java
Entity entity = new Entity();
entity.addComponent(new MoveSpeedComponent());
entity.addComponent(new ColorComponent());

// some time later we can make it immovable
entity.removeComponent(MoveSpeedComponent.class);

// or change a component's value like a normal field
entity.getComponent(ColorComponent.class).ifPresent(color -> {
    color.setValue(Color.RED);
});
```

In addition, this approach isolates each component.
This means we can attach it to _any_ entity and modify it on its own.

## Control

TODO