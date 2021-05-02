### Graphics & UI

* JavaFX 16
* Scrollable (Parallax) Background
* Particle System
* Dynamic Texture Manipulation
* Sprite Sheet Animations
* Entity / UI Animations (+ interpolators)
* Adaptive Resolution (w and w/o Fullscreen)
* Customizable Intro Video / Animation
* Customizable Main Menu / Game Menu
* Customizable UI elements (Dialogs, Bars, Buttons, etc)<br/><img src="https://raw.githubusercontent.com/AlmasB/git-server/master/storage/images/progress_bar.jpg" width="256" /><br/><img src="https://raw.githubusercontent.com/AlmasB/git-server/master/storage/images/profile.jpg" width="256" />
* Customizable Global CSS for menus / UI elements
* Post-render Effects<br/><img src="https://raw.githubusercontent.com/AlmasB/git-server/master/storage/images/fxgl_color.jpg" width="256" />

### Application Framework

* Global / Scoped Event Bus
* Time Management System (in-game time + real time)
* Multithreading / Async Tasks
* Console / File Logging
* Performance Monitor + Profiling
* Developer Panel
* Developer Console
* CVar (globally accessible JavaFX properties)
* GC-free Object Pooling
* Application State Machine
* DSL (domain specific language, available in Java and Kotlin)

### Gameplay (`fxgl-gameplay`)

* Variable framerate game loop
* 2D / 3D
* Entity-Component model
* Narrative dialogue and cutscene system
* Shop and inventory API
* Quick Time Events (QTE)<br/><img src="https://raw.githubusercontent.com/AlmasB/git-server/master/storage/images/QTE.jpg" width="256" />
* Achievement System
* Notification System<br/><img src="https://raw.githubusercontent.com/AlmasB/git-server/master/storage/images/achievement.jpg" width="256" />
* Saving / Loading System
* User Profiles (Save/Load/Restore Game Settings)
* Level Parsers (.txt, .tmx [Tiled Map Editor Support](http://www.mapeditor.org/))

### Physics (`fxgl-entity`)

* [JBox2D](https://github.com/jbox2d/jbox2d) integration 
* FXGL Physics (BBox + SAT)
* Unified Collision Handling (JBox2D + FXGL physics)

### AI

* A* Pathfinding
* FSM (Finite State Machine)
* SenseAI (hearing)

### Input

* Key, mouse, controller, touchscreen Bindings
* Bindings management (players can rebind actions in the game)
* Input mocking

### I/O

* IO Task Mechanism (exceptionless functional paradigm)
* Networking (TCP and UDP)
* 1-1 and 1-n Server-Client Support
* Asset Management (`.png`, `.jpg`, `.wav`, `.mp3`, `.txt`, `.json`, `.lang`, `.properties`, `.fxml`, `.css`, `.ttf/.otf`, custom)