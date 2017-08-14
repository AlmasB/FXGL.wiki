## Latest Release Features

### Graphics & UI

* JavaFX 8
* Multi-Layer Rendering
* Canvas Particle System
* Dynamic Texture Manipulation
* Sprite Sheet Animations
* Adaptive Resolution (w and w/o Fullscreen)
* Customizable Intro Video / Animation
* Customizable Main Menu / Game Menu (3 built-in menu styles)
* Customizable UI elements (Dialogs, Bars, Buttons, etc)<br/><img src="https://raw.githubusercontent.com/AlmasB/git-server/master/storage/images/progress_bar.jpg" width="512" /><br/><img src="https://raw.githubusercontent.com/AlmasB/git-server/master/storage/images/profile.jpg" width="512" />
* Customizable Global CSS for menus / UI elements
* Post-render Effects

### Application Framework

* Global / Scoped Event Bus
* Time Management System (in-game time + real time)
* Multithreading / Async Tasks (+kotlin coroutines)
* Console / File Logging
* Performance Monitor + Profiling
* Developer Panel
* GC-free Object Pooling
* Annotations Metaprogramming
* Application State Machine

### Input

* Key & Mouse Bindings
* Bindings Management (players can rebind actions in the game)
* Full Input Mocking

### I/O

* IO Task Mechanism (functional paradigm)
* Networking (TCP and UDP)
* 1-1 Server-Client Support
* Asset Management (".png", ".jpg", ".wav", ".mp3", ".txt", ".json", ".kv", ".properties", ".fxml", ".css", ".ttf/.otf", custom)

### Physics

* [JBox2D](https://github.com/jbox2d/jbox2d) Integration 
* FXGL Physics (BBox + SAT)
* Unified Collision Handling (JBox2D + FXGL physics)

### Utilities

* Commonly used data structures and algorithms from various frameworks

### Gameplay

* Full Game Loop
* Entity Component Control System
* Quick Time Events (QTE)<br/><img src="https://raw.githubusercontent.com/AlmasB/git-server/master/storage/images/QTE.jpg" width="256" />
* Achievement System
* Notification System<br/><img src="https://raw.githubusercontent.com/AlmasB/git-server/master/storage/images/achievement.jpg" width="512" />
* Saving / Loading System
* User Profiles (Save/Load/Restore Game Settings)
* Level Parsers (.txt, .json [Tiled Map Editor Support](http://www.mapeditor.org/) using [jackson](https://github.com/FasterXML/jackson-databind))
* Quest Tracker<br/><img src="https://raw.githubusercontent.com/AlmasB/git-server/master/storage/images/quests.jpg" width="512" />

### AI

* [gdxAI](https://github.com/libgdx/gdx-ai) Integration
* A* Pathfinding
* GOAP (Goal-Oriented Action Planning)
* FSM (Finite State Machine)
* JavaScript Behavior Injections (for entities) + JavaScript FXGL Environment Variables<br/><br/><img src="https://raw.githubusercontent.com/AlmasB/git-server/master/storage/images/JS.jpg" width="768" />

If you have a use case (feature) that FXGL doesn't cover, raise an issue, carefully describing the use case.

FXGL, from its core to its shell, uses various JavaFX features and its programming model.
This allows FXGL to seamlessly integrate into the JavaFX platform.
However, such approach does have drawbacks.
For example, we can't abstract away the core / framework and provide a different (non-JavaFX) back-end.
Hence, supporting platforms that don't natively provide a JavaFX back-end is not trivial.