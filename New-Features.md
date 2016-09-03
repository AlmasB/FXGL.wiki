This is a list of features that need to be tested/clarified/justified/answered before implementation.

1. Data Encryption (for saves and network packets). 
2. Data Compression (for saves and network packets) [Apache Commons Compress](https://commons.apache.org/proper/commons-compress/).
3. Streaming (game scene?) to remote machine
4. Physics / AI / Update on separate threads
5. DB or file system storage, especially for server side
6. Benchmark LinkedList vs ArrayList for entities
7. Port to Android/iOS via Gluon/RoboVM (not likely until full Java 8 Support)
8. Data parsers integration (json, xml), e.g. [jackson databinds](https://github.com/FasterXML/jackson-databind)
9. Integrate (relevant) left jbox2d features
10. Add extra menu styles
11. Compile useful free license assets from different genres into a pack
12. 2D Lighting (it seems we can only apply a single light source to a node in 2D, is this correct?). There is some light & shadow experimental code added in 0.2.7
13. ~~Persistent data for game saves + data structure (only remember Component and reassemble controls on deserialization)~~ Done in 0.2.4
14. Package assets in a separate file (this may be difficult due to AudioClip/Media being able to instantiate only from source URI)
15. Game Updater (game goes to server IP, checks latest version, compares with current, asks user if he wants the update)
16. ~~Quick time events~~ Done in 0.2.5
17. ~~Replace FXGLLogger with Log4j2~~ Done in 0.2.2
18. ~~Play intro video instead of animation~~ Done in 0.2.5
19. Would be nice to have more unit tests
20. Security manager to ensure code is not run from unsafe places
21. ~~UI type, to replace Parent for loadFXML(), we would then query UI itself, it would have UIController etc.~~ Done in 0.2.7
22. Unify how FXGL system properties are added. Currently we have GameSettings + system.properties. Would be nice to have them in 1 place or are they truly different? They are both loaded approx. at the same time though.
23. It would be nice to use something like [SpiderMonkey](https://jmonkeyengine.github.io/wiki/jme3/maven.html) (JMonkey networking lib), which is a lot more sophisticated than our own networking. Add built-in multiplayer options?
24. ~~Prototype entities for cloning, ability to clone an entity and all of its components / controls.~~ Done in 0.2.4
25. ~~Routine templates or strategy injections to modify an existing behaviour?~~ Done in 0.2.5
26. Efficient data structures for various use cases, e.g. for platformers - store adjacent platforms as a single continuous block, for RPGs - where an entity can be duplicated, store them efficiently, etc.
27. Localization via .properties?
28. Add native installer generation to deployment chain, possibly using [jfx-plugin](https://github.com/javafx-maven-plugin/javafx-maven-plugin)
29. As the codebase grows we need a way to manage our memory, especially for larger projects, or it'll be difficult to track down specific problems.
30. Quadtree for optimizing collision detection.
31. JavaFX seems to allocate a 20 MB `int[]`(?) each time an `AudioClip` (.wav 118k file) is played. Interestingly this doesn't happen when using Java Sound API. Perhaps JavaFX 9 handles this better. Alternatively we can create a Java Sound API provider for `AudioPlayer` service.
32. Can we make [dokka](https://github.com/Kotlin/dokka) generate javadoc from kotlin so it integrates with java's javadoc?
33. Can we use [teavm](https://github.com/konsoletyper/teavm) to port to web? The system design will probably need some reworking.