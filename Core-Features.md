## Latest Release Features

Graphics & UI | Application Framework
:---:    | :---:
JavaFX 8  | Global / Scoped Event Bus
Multi-Layer Rendering | Time Management System (in-game time + real time)
Canvas Particle System | Multithreading / Async Tasks
Dynamic Texture Manipulation | [Log4j2](http://logging.apache.org/log4j/2.x/) Logging
Sprite Sheet Animations | Performance Monitor + Profiling
Target Screen Resolution (+Fullscreen) | Global Services Framework
Customizable Intro Video / Animation | Developer Panel
Customizable Main Menu / Game Menu (3 built-in menu styles) | GC-free Object Pooling
Customizable UI elements (Dialogs, Bars, Buttons, etc)<br/><img src="https://raw.githubusercontent.com/AlmasB/git-server/master/storage/images/progress_bar.jpg" width="512" /><br/><img src="https://raw.githubusercontent.com/AlmasB/git-server/master/storage/images/profile.jpg" width="512" /> | 
Customizable Global CSS for menus / UI elements | Annotations Metaprogramming
Post-processing Effects | Application State Machine


User Input | I/O
:---:      | :---:
Key & Mouse Bindings | IO Task Mechanism / Networking (TCP and UDP)
Full Input Mocking   | Asset Management (".png", ".jpg", ".wav", ".mp3", ".txt", ".ttf/.otf", custom)


Physics |   Utilities
:---: | :---:
[JBox2D](https://github.com/jbox2d/jbox2d) Integration | Commonly used data structures and algorithms from various frameworks
FXGL Physics (BBox + SAT) |
Unified Collision Handling (JBox2D + FXGL physics) |


Gameplay | AI
:---:    | :---:
Entity Component Control System | [gdxAI](https://github.com/libgdx/gdx-ai) Integration
Full Game Loop                              | A* Pathfinding
Quick Time Events (QTE)<br/><img src="https://raw.githubusercontent.com/AlmasB/git-server/master/storage/images/QTE.jpg" width="256" /> | JavaScript Behavior Injections (for entities) + JavaScript FXGL Environment Variables<br/><br/><img src="https://raw.githubusercontent.com/AlmasB/git-server/master/storage/images/JS.jpg" width="768" />
Achievement System| GOAP
Notification System<br/><img src="https://raw.githubusercontent.com/AlmasB/git-server/master/storage/images/achievement.jpg" width="512" /> | FSM
Saving / Loading System |
User Profiles (Save/Load/Restore Game Settings) |
Level Parsers (.txt, .json [Tiled Map Editor Support](http://www.mapeditor.org/) using [jackson](https://github.com/FasterXML/jackson-databind))|
Quest Tracker<br/><img src="https://raw.githubusercontent.com/AlmasB/git-server/master/storage/images/quests.jpg" width="512" />|

If you have a use case (feature) that FXGL doesn't cover, raise an issue, carefully describing the use case.

FXGL, from its core to its shell, uses various JavaFX features and its programming model.
This allows FXGL to seamlessly integrate into the JavaFX platform.
However, such approach does have drawbacks.
For example, we can't abstract away the core / framework and provide a different (non-JavaFX) back-end.
Hence, supporting platforms that don't natively provide a JavaFX back-end is not trivial.
Nevertheless, running on web or mobile was never a goal for FXGL, but rather an icing on the cake.
The situation may change if and when Java 9 or Gluon provide a more straightforward way to run on mobile.