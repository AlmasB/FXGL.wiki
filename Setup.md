## Setup
Choose setup steps based on your IDE/build tool.

## Setup (Maven)
```maven
<repository>
    <id>jitpack.io</id>
    <url>https://jitpack.io</url>
</repository>

<dependency>
    <groupId>com.github.AlmasB</groupId>
    <artifactId>FXGL</artifactId>
    <version>0.1.8</version>
</dependency>
```

## Setup (Gradle)
```gradle
repositories {
    // ...
    maven { url "https://jitpack.io" }
}

dependencies {
    compile 'com.github.AlmasB:FXGL:0.1.8'
}
```

## Setup (NetBeans, tested with 8.0.2)
1. File -> New Project -> Java -> Java Application -> Next
2. Choose Project Name (optional: create main class) -> Finish
3. In the Projects view, right-click Libraries -> Add Jar/Folder -> Navigate and Select downloaded FXGL jar

## Setup (Eclipse, tested with 4.5.1)
1. File -> New Java Project
2. Choose Project Name -> Finish
3. Right-click on the created project -> Build Path -> Configure Build Path -> 
    Libraries Tab -> Add External JAR -> Navigate and Select downloaded FXGL jar
    
## Setup (IntelliJ IDEA, tested with 15)
1. Create Project
2. File -> Project Structure
3. Libraries -> Add Java -> Navigate and Select downloaded FXGL jar