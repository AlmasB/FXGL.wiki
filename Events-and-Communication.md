There are two established types of communication between FXGL and your game: listeners and events. Both typically emit the same callback reports. Roughly speaking, listeners were designed to be used by internal FXGL modules, while events fired via the global event bus were designed for games that use FXGL. In short, you can use either but event handling is preferred.

**Note:** generally where a listener and an event handler can be used, the listeners will be fired first and then the event will be fired via the event bus.

## Listeners

TODO

## Event Bus

There is single global event bus that brings all FXGL modules together, including your game. You can obtain the reference to it as follows:

```java
EventBus bus = FXGL.getEventBus();
```

TODO: add / remove

## Creating Custom Events

All the events that get passed between the modules are standard JavaFX events. This means that you can easily create new custom events by simply extending JavaFX `Event` class.

So, let's create our own event. Imagine that you have a game where the player can pick up various things by going over them (essentially colliding with them). You might have implemented the collision handler in a different class (which is the preferred way). However, now you need to communicate this back to the game app class and using events is a very neat way of doing so. Consider the `PickupEvent` class below:

```java
public class PickupEvent extends Event {

    public static final EventType<PickupEvent> ANY
            = new EventType<>(Event.ANY, "PICKUP_EVENT");

    public static final EventType<PickupEvent> COIN
            = new EventType<>(ANY, "COIN_PICKUP");

    public static final EventType<PickupEvent> POWERUP
            = new EventType<>(ANY, "POWERUP_PICKUP");

    private Entity pickup;

    public PickupEvent(EventType<? extends Event> eventType, Entity pickup) {
        super(eventType);
        this.pickup = pickup;
    }

    public Entity getPickup() {
        return pickup;
    }
}
```

We first extend `Event`, then we define types of our custom event. This allows us to add a subtype, so to speak, to the event because perhaps we want to know whether it was a coin or a powerup that we picked up. Of course we could query the pickup itself but with event types we can later make the event bus listen for particular events and filter out those we don't need. Therefore, it is best to use event types where appropriate. As you can see, the event object also carries the entity that we picked up, so this demonstrates how you "attach" objects to the event.