# IAdaptiveItemCallback #

```
boolean isHoldingAdaptiveItem(
    Minecraft minecraft,
    LivingEntity entity
)
```

This callback can be used to implement custom switching behaviour for the adaptive crosshair for any item held.
The final result is calculated from all partial results using a logical OR.

### Parameters ###
* minecraft - The Minecraft instance
* entity - The current camera entity

### Returns ###
* Boolean - `true` if the dynamic crosshair should be displayed, `false` if the static crosshair should be displayed

# ICameraCouplingCallback #

```
boolean isForcingCameraCoupling(
    Minecraft minecraft
)
```

This callback can be used to implement custom camera coupling rules.
The final result is calculated from all partial results using a logical OR.

### Parameters ###
* minecraft - The Minecraft instance

### Returns ###
* Boolean - `true` if the camera should be coupled, `false` if the camera can be decoupled

# ITargetCameraOffsetCallback #

This callback can be used to implement custom target camera offsets.
There are two distinct methods, invoked at different time steps of the camera offset calculation.
Both methods provide a default NOP implementation.

```
Vec3 pre(
    IShoulderSurfing instance,
    Vec3 targetOffset,
    Vec3 defaultOffset
)
```

### Parameters ###
* instance - The IShoulderSurfing instance
* targetOffset - The target offset for the camera
* defaultOffset - The default offset for the camera, without any prior modifications

### Returns ###
* Vec3 - The modified target offset for the camera

---

```
Vec3 post(
    IShoulderSurfing instance,
    Vec3 targetOffset,
    Vec3 defaultOffset
)
```

### Parameters ###
* instance - The IShoulderSurfing instance
* targetOffset - The target offset for the camera, after offset multipliers have been applied
* defaultOffset - The default offset for the camera, without any prior modifications

### Returns ###
* Vec3 - The modified target offset for the camera
