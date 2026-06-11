# Migration from version 4
Version 5 of Shoulder Surfing Reloaded introduces major changes to the API.
The most significant change is the switch from callbacks to an event system.
The following sections show you how to migrate an existing plugin for Shoulder Surfing Reloaded 4 to Shoulder Surfing Reloaded 5.

## Plugin registration
The format of `shouldersurfing_plugin.json` has changed.
Instead of an `entrypoint` field, it now contains a `entrypoints` field, which of JSON array type.
This allows the specification of multiple entrypoints for a single mod file.

```diff
{
-    "entrypoint": "com.example.ExamplePlugin"
+    "entrypoints": [
+        "com.example.ExamplePlugin"
+    ]
}
```

## Migrating callbacks to events
Shoulder Surfing Reloaded 5 replaces the callback system with a new event system.
Events need be registered to the event bus in the `register` method of a Shoulder Surfing plugin (see [Plugins](/API-Documentation-v5-Plugins)).
Instead of an `IShoulderSurfingRegistrar` instance, the `register` method now receives a single `IEventBus` instance:

```diff
public class ExamplePlugin implements IShoulderSurfingPlugin {
    @Override
-    public void register(IShoulderSurfingRegistrar registrar) {
+    public void register(IEventBus eventBus) {
    }
}
```

Registration is outlined in the [Events](/API-Documentation-v5-Events) section of the documentation.
The following table provides a mapping of legacy callback methods to events:

| Callback class                    | Callback method               | Event                                |
|-----------------------------------|-------------------------------|--------------------------------------|
| IAdaptiveItemCallback             | isHoldingAdaptiveItem         | ComputePlayerAimStateEvent           |
| ICameraCouplingCallback           | isForcingCameraCoupling       | ComputeCameraCouplingEvent           |
| ICameraEntityTransparencyCallback | getCameraEntityAlpha          | ComputeCameraEntityTransparencyEvent |
| ICameraRotationSetupCallback      | pre                           | SetupCameraRotationEvent             |
| ICameraRotationSetupCallback      | post                          | SetupCameraRotationEvent             |
| IPlayerInputCallback              | isForcingVanillaMovementInput | ForceVanillaPlayerInputEvent         |
| IPlayerStateCallback              | isAttacking                   | ComputePlayerAttackStateEvent        |
| IPlayerStateCallback              | isInteracting                 | ComputePlayerInteractionStateEvent   |
| IPlayerStateCallback              | isPicking                     | ComputePlayerPickStateEvent          |
| IPlayerStateCallback              | isUsingItem                   | ComputePlayerUseItemStateEvent       |
| IPlayerStateCallback              | isRidingBoat                  | ComputePlayerRideBoatStateEvent      |
| ITargetCameraOffsetCallback       | pre                           | ComputeTargetCameraOffsetEvent       |
| ITargetCameraOffsetCallback       | post                          | ComputeTargetCameraOffsetEvent       |
| ITickableCallback                 | tick                          | TickEvent                            |
