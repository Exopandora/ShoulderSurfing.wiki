# Gradle Setup #

To get stared with plugin development for Shoulder Surfing you need to add the following to your `build.gradle`


## Buildscript Configuration ##

### Adding Repositories ###

```kotlin
repositories {
    maven("https://www.cursemaven.com") {
        content {
            includeGroup("curse.maven")
        }
    }
}
```

### Adding Dependencies ###

The latest api version of Shoulder Surfing can be found [here](https://www.curseforge.com/minecraft/mc-mods/shoulder-surfing-reloaded/files/all).
Note that this is the file id and _not_ the version of ShoulderSurfing.

#### Forge ####

```kotlin
dependencies {
    implementation("curse.maven:shoulder-surfing-reloaded-243190:${shouldersurfing_api_version}")
}
```

#### Fabric ####

```kotlin
dependencies {
    modImplementation("curse.maven:shoulder-surfing-reloaded-243190:${shouldersurfing_api_version}")
}
```

#### NeoForge ####

```kotlin
dependencies {
    implementation("curse.maven:shoulder-surfing-reloaded-243190:${shouldersurfing_api_version}")
}
```

# API #

Starting with version 4.0.0, Shoulder Surfing provide a public interface to access previously internal values for third party mod developers through its API package.
The API can be accessed in the following way:

```java
ShoulderSurfing.getInstance()
```

**NOTE**: A mod loader specific implementation must be present at runtime.
