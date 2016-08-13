The easiest way to get FXGL into your projects is via Maven or Gradle.
Alternatively, you can get the latest uber-jar from [Releases](https://github.com/AlmasB/FXGL/releases).
Version 0.2.5 is latest at the time of writing.

### Maven
```maven
<repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
</repository>

<dependency>
    <groupId>com.github.AlmasB</groupId>
    <artifactId>FXGL</artifactId>
    <version>0.2.5</version>
</dependency>
```

### Gradle
```gradle
repositories {
    maven { url "https://jitpack.io" }
}

dependencies {
    compile 'com.github.AlmasB:FXGL:0.2.5'
}
```

## Setup Tutorials

There are also a few setup tutorials available:
* [Eclipse](https://www.youtube.com/watch?v=2kLIXDhEGo0)
* [IntelliJ](https://www.youtube.com/watch?v=ZM2NuvMG4cg)

## Version Check

When using `Developer` or `Debug` application mode, FXGL will contact the server to check if there is a new version available (by default every 7 days). It is recommended that you use the latest version.