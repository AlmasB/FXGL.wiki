If you are unfamiliar with the term `ECS` I suggest that you have a look at [this](https://en.wikipedia.org/wiki/Entity_component_system) first. Just don't forget to come back.

In FXGL we use the [Ents](https://github.com/AlmasB/Ents) library as our foundation. The main difference between a standard ECS model and Ents is that instead of systems that work on a group of entities, we have controls that are associated with an individual entity (like in jMonkey Engine).

## Entity

Any game object that you can think of - player, coin, power-up, wall, dirt, particle, weapon, etc. - is an entity.
Similar to how any non-primitive type in Java is a subclass of `Object`, most of your game objects will be instances of `Entity` or more specialized `GameEntity`. By itself an entity is nothing but a generic object. Components and controls allow us to shape that entity to be anything we like.

## Component

TODO

## Control

TODO