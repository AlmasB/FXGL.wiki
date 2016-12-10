## FXGL

FXGL (FX Game Library) is a game development library based on JavaFX 8.

## Use Case

FXGL is primarily targeted at students who want to learn and improve game development skills.
The framework is perfect for assignments where one needs to write a simple game or a demo.
It is, however, important to ensure that the use of external libraries is allowed in the assignment brief.
The library also suits hobby projects, since these
tend to be graphically simple and focused on the gameplay instead.

One of the main reasons why FXGL is unsuitable for commercial projects is the fact
that the underlying graphics framework has limited support for 3D, mobile and web.
So, if you plan on having a career of a full-time game developer, you
might as well focus on libraries that can produce high quality games: [libGDX](https://github.com/libgdx/libgdx), [JMonkey](https://github.com/jMonkeyEngine/jmonkeyengine) (note: only Java libraries are given).
Having said that, there is nothing stopping you from packaging the Java Runtime Environment with your game
and targeting the desktop market.

FXGL can be used for fast prototyping and does not require native libraries.
Hence, the setup process is trivial, simply import the library as any other and you are good to go.

## Philosophy

FXGL tries very hard to be as simple as possible, at least externally, while providing access to a wide range of real-world game development tools and techniques. This simplicity is often achieved at the expense of limited flexibility. However, for beginners this can be beneficial, as it is easier to learn when there is just one way of doing things. Nevertheless, experienced programmers can go a bit deeper into the framework and play around with various available API. FXGL draws inspiration from a number of existing game frameworks:

* [libGDX](https://github.com/libgdx/libgdx)
* [jMonkey](https://github.com/jMonkeyEngine/jmonkeyengine)
* [CRYENGINE](https://github.com/CRYTEK-CRYENGINE/CRYENGINE)
* [X-Ray](https://github.com/OpenXRay/xray-16)
* [OpenJK](https://github.com/JACoders/OpenJK)