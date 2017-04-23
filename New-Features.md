This is a list of features that need to be tested/clarified/justified/answered before implementation.

1. Data Encryption (for saves and network packets). 
2. Data Compression (for saves and network packets) [Apache Commons Compress](https://commons.apache.org/proper/commons-compress/).
3. Streaming (game scene?) to remote machine
4. Physics / AI / Update on separate threads
5. DB or file system storage, especially for server side
7. Port to Android/iOS via Gluon/RoboVM (not likely until full Java 8 Support)
9. Integrate (relevant) left jbox2d features
10. Add extra menu styles
11. Compile useful free license assets from different genres into a pack
12. 2D Lighting (it seems we can only apply a single light source to a node in 2D, is this correct?). There is some light & shadow experimental code added in 0.2.7
14. Package assets in a separate file (this may be difficult due to AudioClip/Media being able to instantiate only from source URI)
15. Game Updater (game goes to server IP, checks latest version, compares with current, asks user if he wants the update)
19. Would be nice to have more unit tests
20. Security manager to ensure code is not run from unsafe places
22. Unify how FXGL system properties are added. Currently we have GameSettings + system.properties. Would be nice to have them in 1 place or are they truly different? They are both loaded approx. at the same time though.
23. It would be nice to use something like [SpiderMonkey](https://jmonkeyengine.github.io/wiki/jme3/maven.html) (JMonkey networking lib), which is a lot more sophisticated than our own networking. Add built-in multiplayer options?
26. Efficient data structures for various use cases, e.g. for platformers - store adjacent platforms as a single continuous block, for RPGs - where an entity can be duplicated, store them efficiently, etc.
27. Localization via .properties?
28. Add native installer generation to deployment chain, possibly using [jfx-plugin](https://github.com/javafx-maven-plugin/javafx-maven-plugin)
30. Quadtree or other data structures for optimizing collision detection.
31. JavaFX seems to allocate a 20 MB `int[]`(?) each time an `AudioClip` (.wav 118k file) is played. Interestingly this doesn't happen when using Java Sound API. Perhaps JavaFX 9 handles this better. Alternatively we can create a Java Sound API provider for `AudioPlayer` service.
32. Can we make [dokka](https://github.com/Kotlin/dokka) generate javadoc from kotlin so it integrates with java's javadoc? It seems we need to set sourceDirs to src/main/java **and** src/main/kotlin, which maven doesn't like.
33. Can we use [teavm](https://github.com/konsoletyper/teavm) to port to web? The system design will probably need some reworking.
1. [Richer JS](https://github.com/AlmasB/FXGL/issues/210)
1. Make Entity/GameEntity reusable? At the moment, once they are cleaned, they are invalid. Also make Component / Control reusable?
1. Wrapper around `FixtureDef` and `BodyDef`?
1. We want the dialogs to be easily styleable by framework users. It seems the best way is to apply overridable CSS?
1. Can we catch exceptions related to usage of FXGL before it is initialized, e.g. if something is instantiated at the instance level within the  subclass of `GameApplication`?
1. Will the design benefit from having a dedicated reflection wrapper API, since we use quite a lot of it?
1. Do we want an option in the menu to allow using less intensive effects, e.g. with/without blur?
1. In our unit tests we have multiple calls to `FXGL.configure()`, can we have a single mocking point?
1. Do we want to assign each `Entity` a unique non-reusable id?
1. Prototype for data, e.g. json file containing enemy data, where each enemy can 'extend' a prototype.
1. Pivot point for transformations on an entity with a view
1. Can we split Display into a dialog service and a data structure? The goal is to hide things like `initAndShow()`, while giving access to dialogs.