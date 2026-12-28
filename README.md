# DanzmannCameras

Modular camera support for player-controlled Pawns. The Look Component sends mouse and gamepad input to the Player Controller, whose Control Rotation can drive the view and character orientation. The Look Component binds to the active Danzmann Input Profile when the Pawn applies it.

The plugin includes a Gameplay Cameras setup in its Content folder. `CA_Default` and `CDE_Default` are the camera asset and director. The bundled rigs cover third-person default and aim views, collision push, and clipping planes.

> Install [DanzmannInput](https://github.com/iVcente/DanzmannInput) alongside this plugin. The descriptor enables ModularGameplay. Enable Unreal's Gameplay Cameras plugin in the host project to use the bundled camera assets or the example below. Set the default input component in `Config/DefaultInput.ini`:
> ```ini
> [/Script/Engine.InputSettings]
> DefaultInputComponentClass=/Script/DanzmannInput.DanzmannEnhancedInputComponent
> ```
> Also, the active Input Profile must pair `InputAction.Look.Mouse` and `InputAction.Look.Gamepad` with `UInputAction`s.

## Concepts

- `UDanzmannLookComponent` (`UPawnComponent`, implements `IDanzmannInputBinderInterface`): binds the mouse and gamepad `Look` Input Actions and feeds the owning Pawn's Control Rotation.
  - `BindInputActions(EIC, Profile)`: binds `InputAction.Look.Mouse` and `InputAction.Look.Gamepad` on `ETriggerEvent::Triggered`. The engine consumes the accumulated look input each tick;
  - `Input_LookMouseTriggered(Value)`: scales the per-frame mouse delta by `MouseYawSensitivity` and `MousePitchSensitivity`. Use `bSmoothMouseInput` and `MouseSmoothingTime` to apply optional low-pass smoothing;
  - `Input_LookGamepadTriggered(Value)`: scales the stick's analog rate by `GamepadYawSpeed`, `GamepadPitchSpeed`, and delta time;
  - Both handlers call `AddControllerYawInput()`/`AddControllerPitchInput()` on the owning Pawn and never own or write Control Rotation themselves -- `APlayerController::UpdateRotation()` applies (and pitch-clamps) the accumulated input each tick, after which both the Gameplay Camera rig and the Mover Component (via `APlayerController::GetControlRotation()`) read the result.
- Binding is automatic. The Component implements `IDanzmannInputBinderInterface`, so the owning Pawn's `UDanzmannEnhancedInputComponent` discovers it during the apply scan and calls `BindInputActions()` -- the Pawn never references the Component to wire it up.

### Why a separate Component (and not a camera subclass)

The natural design would be a `UGameplayCameraComponent` subclass that also binds look input. That is not possible in C++ across a module boundary: `UGameplayCameraComponent` and its base `UGameplayCameraComponentBase` are declared `MinimalAPI`, so their virtuals and `AddReferencedObjects()` are not DLL-exported and the linker cannot resolve a subclass's vtable from another module. Look input therefore lives in its own `UPawnComponent`, paired with a stock `UGameplayCameraComponent` on the Pawn.

### Pitch limits

Set `ViewPitchMin` and `ViewPitchMax` on the project's Player Camera Manager when the project needs custom limits. `APlayerController::UpdateRotation()` applies those limits to Control Rotation.

## Usage

```cpp
// 1. Give the player Pawn a stock Gameplay Camera Component and a Look Component.
//    The Look Component needs no configuration -- it sources its binding from the active profile.
AMyPlayerPawn::AMyPlayerPawn(const FObjectInitializer& ObjectInitializer)
    : Super(ObjectInitializer)
{
    GameplayCamera = CreateDefaultSubobject<UGameplayCameraComponent>(FName("GameplayCamera"));
    GameplayCamera->SetupAttachment(MainSkeletalMesh);

    LookComponent = CreateDefaultSubobject<UDanzmannLookComponent>(UDanzmannLookComponent::ComponentName);
}

// 2. The active UDanzmannInputProfile must map InputAction.Look.Mouse and
//    InputAction.Look.Gamepad to UInputActions (authored in the Editor). DanzmannInput's apply
//    pipeline then calls UDanzmannLookComponent::BindInputActions() automatically on possession.
```

That is the whole integration. Whether look pitch feels inverted is an authoring choice on the `Look` Input Actions' Mapping Context (a `Negate` modifier on the Y axis) -- the Component applies sensitivity/smoothing but never inverts the axis itself.

## Flow at a glance

```
Look Input Actions (Triggered)   [Mouse = delta | Gamepad = rate]
  └─ UDanzmannLookComponent::Input_LookMouseTriggered() / Input_LookGamepadTriggered()
       ├─ Pawn->AddControllerYawInput()              Mouse: delta * sensitivity (optional smoothing) | Gamepad: rate  * speed * delta time
       └─ Pawn->AddControllerPitchInput()             
APlayerController::UpdateRotation()  (each tick)         -> applies input, clamps pitch (ViewPitchMin/ViewPitchMax)
  └─ Control Rotation
       ├─ UGameplayCameraComponent Camera Rig                   -> orients the view
       └─ UDanzmannMoverComponent (GetControlRotation()) -> orient-to-control / aim
```

---

Part of the Danzmann plugin suite. See also [`DanzmannInput`](https://github.com/iVcente/DanzmannInput) and [`DanzmannExperiences`](https://github.com/iVcente/DanzmannExperiences).
