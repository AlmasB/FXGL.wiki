If you are unfamiliar with the term `ECS`, have a look at [this](https://en.wikipedia.org/wiki/Entity_component_system) first.
Just don't forget to come back 😄.

The main difference between a standard `ECS` model and FXGL ECS is how the `System` is implemented.
In FXGL we call it `Control`.
A `System` works on a group of entities, while `Control` is associated with an individual entity.
Nevertheless, both define entity behavior.

## Entity

Any game object that you can think of (player, coin, power-up, wall, dirt, particle, weapon, etc.) is an entity.
Similar to how any (non-primitive) type in Java is a subclass of `Object`, your game objects will be instances of `Entity` or more specialized `GameEntity`.
By itself an entity is nothing but a generic object.
Components and controls allow us to shape that entity to be anything we like.

## Component

From Google:
>a part or element of a larger whole, especially a part of a machine or vehicle.

In our context, a component is a part of an entity.
Strictly speaking, a component is a data structure that includes means of modifying and querying the data.
It is similar to how instance fields are added to the class definition:

```java
class Car {
    int moveSpeed;
    Color color;
}
```

The `Car` class contains an instance field `moveSpeed`, implying that it can move.
Now imagine we also have a player character, who, too, can move.
We can add `moveSpeed` to the `Player` class.
However, there are many other movable game objects.
So maybe we should use inheritance instead and have an abstract class `MovableGameObject`, or better still an interface `Movable`.
That's good and all but what if we want an object that sometimes can move and sometimes cannot, e.g. a car controlled by the player can move, but it cannot move by itself.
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
entity.getComponentOptional(ColorComponent.class).ifPresent(color -> {
    color.setValue(Color.RED);
});
```

In addition, this approach isolates each component.
This means we can attach it to _any_ entity and modify it on its own.

Note that it is preferred to add any components that you know an entity is going to possess during entity creation.
Then you can enable / disable components as necessary.
For example, `CollidableComponent` signifies that an entity can collide with something.
Say we don't want our entity to be collidable when created.
Instead of adding the component when the entity becomes collidable, it is easier to add the component at creation and disable it.
By doing so we avoid using `getComponentOptional()` and use `getComponent()`.

## Control

We talked about how adding a component is like adding a field.
Well, adding a control is similar to adding a method.
Controls allow us to make an entity do something.
Usually this is done via a control modifying some component.
Let's say we want an entity to be a lift, so that it can carry the player to the top of a mountain.

```java
entity.addControl(new LiftControl());
```

A `Control` has `onUpdate()` method that can be implemented to provide functionality.
This is how a lift control can be potentially implemented (irrelevant code omitted):

```java
@Required(PositionComponent.class)
public class LiftControl extends Control {
    @Override
    public void onUpdate(Entity entity, double tpf) {
        if (timer.elapsed(duration)) {
            goingUp = !goingUp;
            timer.capture();
        }

        position.translateY(goingUp ? -speed * tpf : speed * tpf);
    }
}
```

As you can see, with `@Required()` we can force a check for a particular component on an entity.
In this case, it's `PositionComponent`, since it doesn't make sense to add a lift control to an entity that is not aware of its position in the game world.

Certain controls will have methods that need to be triggered manually.
For example, a very simple player control:

```java
@Required(PositionComponent.class)
public class PlayerControl extends Control {

    // note that this component is injected automatically
    private PositionComponent position;

    private double speed = 0;

    @Override
    public void onUpdate(Entity entity, double tpf) {
        speed = tpf * 60;
    }

    public void up() {
        position.translateY(-5 * speed);
    }

    public void down() {
        position.translateY(5 * speed);
    }

    public void left() {
        position.translateX(-5 * speed);
    }

    public void right() {
        position.translateX(5 * speed);
    }
}
```

So in the input handling section we can bind keys to methods `up`, `down`, etc.
The user will then be able to move the player entity via its control.
The check for required components happens during control addition, so it is important to ensure that all required components are added first.
This is again similar to how a class is designed.
We first add fields and only then methods that work on those fields.

As with components, you can attach a control and disable it if you don't need it straight away but will need it at some later point.

## Action

TODO