# Gradle Setup #

To get stared with developing with Shoulder Surfing Reloaded you need to add the following to your `build.gradle`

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

The latest api version of Shoulder Surfing Reloaded can be found [here](https://www.curseforge.com/minecraft/mc-mods/shoulder-surfing-reloaded/files/all).
Note that this is the file id and _not_ the version of Shoulder Surfing Reloaded.

#### Fabric ####

```kotlin
dependencies {
    modImplementation("curse.maven:shoulder-surfing-reloaded-243190:${shouldersurfing_api_version}")
}
```

#### Forge ####

```kotlin
dependencies {
    implementation("curse.maven:shoulder-surfing-reloaded-243190:${shouldersurfing_api_version}")
}
```

#### NeoForge ####

```kotlin
dependencies {
    implementation("curse.maven:shoulder-surfing-reloaded-243190:${shouldersurfing_api_version}")
}
```
