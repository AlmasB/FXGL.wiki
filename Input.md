In this tutorial we go through various approaches that allow you to handle user input.

**Note:** we are only going to cover FXGL input handling. However, if you ever needed for any reason, you can obtain a reference to the underlying JavaFX Scene object: `getGameScene().getRoot().getScene()` and use JavaFX handling.

## FXGL Input Handling Model

Any input (currently keyboard & mouse) is captured by FXGL internally and handled by a UserAction that is specified by the developer. A UserAction has three states:

* BEGIN (1 tick)
* ACTION (1 or more ticks)
* END (1 tick)

Those states correspond to the user pressing, holding and releasing a key or a mouse button. This 3-state system allows us to provide an easy high-level API for handling any type of input. Consider a UserAction for hitting a golf ball:

```java
UserAction hitBall = new UserAction("Hit") {
    @Override
    protected void onActionBegin() {
        // action just started (key has just been pressed), play swinging animation
    }

    @Override
    protected void onAction() {
        // action continues (key is held), increase swing power
    }

    @Override
    protected void onActionEnd() {
        // action finished (key is released), play hitting animation based on swing power
    }
};
```

## Registering User Action

Now that we have created an action `hitBall`, we can ask the input service to register it:

```java
@Override
protected void initInput() {
    Input input = getInput();

    input.addAction(hitBall, KeyCode.F);
}
```

The second parameter to `addAction()` is the trigger. The trigger can either be a key or a mouse button.
We say that "action" is bound to "trigger", so in this case the `hitBall` action is bound to the `F` key.

## Using Input Bindings

TODO (addInputBinding)

```java
Input input = getInput();

//                                    (action name -> trigger)
input.addInputMapping(new InputMapping("Print Line", KeyCode.F));
```

```java
@OnUserAction(name = "Print Line", type = ActionType.ON_ACTION_BEGIN)
public void printLineBegin() {

}

@OnUserAction(name = "Print Line", type = ActionType.ON_ACTION)
public void printLine() {

}

@OnUserAction(name = "Print Line", type = ActionType.ON_ACTION_END)
public void printLineEnd() {

}
```

## Querying Keyboard/Mouse State

Sometimes it is not convenient to use callbacks: maybe because you don't have access to them, or maybe the code needs to be executed some place else. In those cases you can query various details directly. For example, you can ask the input service whether a key or a mouse button is held (being pressed) at this moment in time:

```java
if (input.isHeld(KeyCode.W)) {
    System.out.println("W is currently held");
}

if (input.isHeld(MouseButton.PRIMARY)) {
    System.out.println("Left mouse button is currently held");
}
```

**Note:** because these keys / buttons are not registered as bindings, they cannot be changed by the user in the control settings. So, this should be used for very special cases and not typical user input.

You can also check the cursor position at any time:

```java
Point2D cursorPointInWorld = input.getMouseXYWorld();
Point2D cursorPointInUI = input.getMouseXYUI();
```

As you can see, we can query the cursor position not only in the game world (scene) but also in the UI overlay.
For games where the screen doesn't move the coordinates will be the same.
However, imagine a platformer like Mario, where you move horizontally and the world (camera) moves with you.
Then the cursor in the world might be somewhere like x = 3400, y = 450, while the cursor in the UI coordinates will be x = 400, y = 450.
It's very useful when your game world layer needs to interact with the UI layer.
Say, you pick up a coin and then the coin slowly moves towards the UI object that counts the coins you've collected, subsequently merging with that object to create a slick animation.
You are limited only by your imagination here (well, and maybe by the lack of shader support but that's besides the point).

For the whole list of methods you can use with the input service check out the javadoc for the [Input](http://almasb.github.io/FXGL/javadoc/com/almasb/fxgl/input/Input.html) interface.

## Mocking User Input

Since FXGL has its own layer of input handling mechanism, you can also mock the input.
This is quite helpful in tutorial levels or cinematic actions, i.e. where you need to do something with the player and have the code that does it, but you don't want the user to do it.
Simply call:

```java
// behaves exactly the same as if the user pressed 'W' on the keyboard
input.mockKeyPress(KeyCode.W);

// behaves exactly the same as if the user released 'W' on the keyboard
input.mockKeyRelease(KeyCode.W);
```

Mocking mouse events can be done in a similar way.
It is given that the input bindings, i.e. actions that you've registered, will be fired accordingly.

## Things to Remember

* Actions must have unique and meaningful names.
* One action <-> one trigger policy, i.e. an action is bound to a single trigger and only a single action can be bound to a trigger.