---
name: jint-actions-scripting
description: >-
  Use this skill when writing or modifying automation actions (BaseAction
  subclasses), Jint script execution, TypeScript IntelliSense generation, or
  ScriptDriver in MyHome.
---

# Jint Scripting, Automation Actions & TypeScript Models

MyHome executes user-authored automation scripts (in `BaseAction`, `ScriptDriver`, `AssistantSystem`, and `BaseSensor.Calibration`) inside an embedded **Jint** JavaScript engine (`MyHome.ExecuteJint` in [MyHome.cs](file:///home/hristo/dev/MyHome/MyHome.cs)).

## Jint Execution Environment

- **Limits** (configured in `MyHome()`): `LimitMemory(100_000_000)` (100 MB), `TimeoutInterval(15 min)`, `MaxStatements(1000)`.
- **Global bindings**:
  - Startup (`MyHome.Setup()`): `DateTime`, `TimeSpan`, `Task`, all `enum` types in the `MyHome` assembly, and `var globals = {};` (persisted in-memory across scripts).
  - Per-execution (`ExecuteJint()`): `logger`, `myHome` (`MyHome` instance), `Rooms` (dictionary keyed by `Room.Name.Replace(" ", "")`), `Devices` (nested dictionary `Devices[RoomNameNoSpaces][DeviceNameNoSpaces]`).
  - Assistant operations (`AssistantSystem.ExecuteOperation()`): also injects `args` (captured regex groups after `ArgumentMapping`).
  - Sensor calibration (`BaseSensor.AddData()`): injects `x`.
- **TypeScript Cast Stripping**: Scripts edited in Monaco (`[UiProperty(true, code: true)]`) may use `expr as TypeName` for editor IntelliSense; `BaseAction`, `ScriptDriver`, and `AssistantSystem` strip ` as \w*` via regex before evaluating `{ <script> }` in Jint.

## Automation Action Types (`Systems/Actions/`)

All actions inherit [BaseAction.cs](file:///home/hristo/dev/MyHome/Systems/Actions/BaseAction.cs) and are managed by [ActionsSystem.cs](file:///home/hristo/dev/MyHome/Systems/ActionsSystem.cs) and [SystemsController.cs](file:///home/hristo/dev/MyHome/Controllers/SystemsController.cs):
- [EventTriggeredAction.cs](file:///home/hristo/dev/MyHome/Systems/Actions/EventTriggeredAction.cs): subscribes to `MyHome.Instance.Events` (`GlobalEventTypes`), filters by `EventType`, `DeviceName`, `TargetRoomName`, and optional `EventData`.
- [SensorTriggeredAction.cs](file:///home/hristo/dev/MyHome/Systems/Actions/SensorTriggeredAction.cs): specializes `EventTriggeredAction` for `GlobalEventTypes.SensorDataAdded`, evaluating `SensorSubname` against `Condition` and `ConditionValue`.
- [ScheduleTriggeredAction.cs](file:///home/hristo/dev/MyHome/Systems/Actions/ScheduleTriggeredAction.cs): triggers once per minute matching `Time` (or `SolarTime` + `Time` offset via `SolarTimes`) and `Days` (day-of-week `1=Monday` or day-of-month).
- [TimeTriggeredAction.cs](file:///home/hristo/dev/MyHome/Systems/Actions/TimeTriggeredAction.cs): repeats every `Interval` (`TimeSpan`) starting from `Time`.

## Monaco Editor & TypeScript Model Generation

- [TypescriptExtensions.cs](file:///home/hristo/dev/MyHome/Utils/TypescriptExtensions.cs) reflects the `MyHome` assembly into TypeScript declarations served by `GET /api/typescript-models` in [ApiController.cs](file:///home/hristo/dev/MyHome/Controllers/ApiController.cs).
- [UI/components/generic/monacoEditorComponent.js](file:///home/hristo/dev/MyHome/UI/components/generic/monacoEditorComponent.js) and [UI/pages/actionsPage.js](file:///home/hristo/dev/MyHome/UI/pages/actionsPage.js) consume these declarations for autocomplete in action and `ScriptDriver` editors.

## Verification & Gotchas

- Remember Jint enforces a **1000-statement limit** — avoid heavy loops in action scripts.
- Spaces are stripped from room and device names in `Rooms` and `Devices` bindings (e.g., `"Living Room"` -> `Rooms.LivingRoom`).
- Test action changes with `dotnet build MyHome.csproj` and trigger via UI or `POST /api/systems/Actions/{actionName}/trigger`.
