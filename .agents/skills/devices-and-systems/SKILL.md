---
name: devices-and-systems
description: >-
  Use this skill when adding or modifying BaseSystem subclasses, Device drivers,
  BaseSensor types, Camera integration, or [UiProperty] metadata in Systems/ and
  Models/.
---

# Devices, Drivers, Sensors & Systems Architecture

MyHome discovers both subsystems and device types dynamically via reflection (`GetSubClasses()` in [Extensions.cs](file:///home/hristo/dev/MyHome/Utils/Extensions.cs)).

## Subsystems (`Systems/`)

- Inherit from [BaseSystem.cs](file:///home/hristo/dev/MyHome/Systems/BaseSystem.cs).
- `MyHome()` automatically instantiates every concrete `BaseSystem` subclass into `MyHome.Systems` (`Name` = class name minus `"System"` suffix) and runs `Setup()` -> background `Update()` loop (1-second interval) -> `Stop()`.
- Existing systems: `DevicesSystem`, `SecuritySystem`, `ActionsSystem`, `AssistantSystem`, `PredictionSystem`.
- Expose properties to Settings / `/api/systems/{name}` with `[UiProperty]` (`[UiProperty(true)]` for editable settings). Expose callable methods for `POST /api/systems/{name}/{funcName}` (parsed via `CallMethod()`).

## Devices, Drivers & Sensors (`Systems/Devices/`)

All devices inherit [Device.cs](file:///home/hristo/dev/MyHome/Systems/Devices/Device.cs) and are listed in `DevicesSystem.Devices` (persisted in `bin/data.json`).

### Drivers (`Systems/Devices/Drivers/`)
- Inherit [BaseDriver.cs](file:///home/hristo/dev/MyHome/Systems/Devices/Drivers/BaseDriver.cs) (or [MqttDriver.cs](file:///home/hristo/dev/MyHome/Systems/Devices/Drivers/Mqtt/MqttDriver.cs)).
- Implement a driver interface from `Systems/Devices/Drivers/Types/` (`ISwitchDriver`, `ILightDriver`, `IAcDriver`, `IMediaDriver`, `ISpeakerDriver`) when applicable — [roomCardComponent.html](file:///home/hristo/dev/MyHome/UI/components/roomCardComponent.html) inspects `$baseTypes` to choose `<media-driver>`, `<speaker-driver>`, or generic `<driver>`.
- Update internal state via `SetState(name, value, call)` so `GlobalEventTypes.DriverStateChanged` fires only on actual changes.
- Guard side-effecting hardware/network actions with `if (MyHome.Instance.BackupMode.Enabled) return;` (see [BackupMode.cs](file:///home/hristo/dev/MyHome/Models/BackupMode.cs)).

### Sensors (`Systems/Devices/Sensors/`)
- Inherit [BaseSensor.cs](file:///home/hristo/dev/MyHome/Systems/Devices/Sensors/BaseSensor.cs).
- Push readings via `this.AddData(DateTime.Now, dict)`.
- **Important behavior in `BaseSensor`**:
  - `SubNamesMap` renames incoming keys; `ArchiveData()` calls `RemoveUnwantedSubData()`, which **drops any sub-reading whose key is not present in `SubNamesMap.Values`** (when `Values` contains unmapped keys). Keep `SubNamesMap` populated for sensor sub-names.
  - `Calibration` evaluates Jint expressions with variable `x` per sub-name before `AggregationMap` (`AverageByTime`, `Average`, `SumDiff`, `Sum`).
  - Readings older than 24 hours are aggregated to 1 entry per day; sensor history is persisted separately in `bin/data_<Room>_<Name>.json` (throttled to once per minute and flushed on `Stop()`).
- **Cameras**: [Camera.cs](file:///home/hristo/dev/MyHome/Systems/Devices/Sensors/Camera.cs) delegates frame capture and motion diffing to [External/cameraCapture.py](file:///home/hristo/dev/MyHome/External/cameraCapture.py) over stdin/stdout and optionally uses ONVIF (`Connected Services/OnvifEvents`).

## `[UiProperty]` & Serialization Checklist

- Decorate persisted settings with `[UiProperty(true, hint, selector, code)]` and live/read-only UI state with `[JsonIgnore] [UiProperty]`.
- Keep a parameterless constructor (can be `private` or `protected`) so `RoomsController.CreateDevice()` and `Newtonsoft.Json` (`AllowNonPublicDefaultConstructor`) can instantiate the type.
- Register any dropdown selector helper in [Selectors.cs](file:///home/hristo/dev/MyHome/Models/Selectors.cs) (or as a method on the class itself).

## Verification

- Build check: `dotnet build MyHome.csproj`
- Verify the new type appears under `GET /api/types/Device` (or `BaseAction`) and creates cleanly via `POST /api/rooms/{room}/devices/create/{type}`.
