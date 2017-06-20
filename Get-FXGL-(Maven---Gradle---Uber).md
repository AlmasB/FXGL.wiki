The easiest way to get FXGL into your projects is via Maven or Gradle.
Alternatively, you can get the latest uber-jar from [Releases](https://github.com/AlmasB/FXGL/releases).
Version 0.3.4 is latest at the time of writing.

### Maven

* [Maven](https://github.com/AlmasB/FXGL-Maven) project if you use Java
* [Maven](https://github.com/AlmasB/FXGL-MavenKt) project if you use Kotlin

Already have `pom.xml`? Then add:

```maven
<dependency>
    <groupId>com.github.almasb</groupId>
    <artifactId>fxgl</artifactId>
    <version>0.3.4</version>
</dependency>
```

### Gradle

* [Gradle](https://github.com/AlmasB/FXGL-Gradle) project if you use Java
* [Gradle](https://github.com/AlmasB/FXGL-GradleKt) project if you use Kotlin

Already have `build.gradle`? Then add:

```gradle
repositories {
    jcenter()
}

dependencies {
    compile 'com.github.almasb:fxgl:0.3.4'
}
```

## Adding FXGL as a Library

If you have never used an external library before, you can follow tutorials for:
* [Eclipse](https://www.youtube.com/watch?v=2kLIXDhEGo0)
* [IntelliJ](https://www.youtube.com/watch?v=ZM2NuvMG4cg)

## Version Check

When using `Developer` or `Debug` application mode, FXGL will contact the server to see if a newer version is available (by default every 7 days).
It is recommended that you use the latest version.