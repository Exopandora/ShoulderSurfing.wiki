# IAdaptiveItemCallback #

```
boolean isHoldingAdaptiveItem(
    Minecraft minecraft,
    LivingEntity entity
)
```

Can be used to implement custom switching behaviour for the adaptive crosshair for any item held.
The final result is calculated from all partial results using a logical OR.

### Parameters ###
* minecraft - The Minecraft instance
* entity - The current camera entity

### Returns ###
* Boolean - `true` if the dynamic crosshair should be displayed, `false` if the static crosshair should be displayed
