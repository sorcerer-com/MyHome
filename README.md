# MyHome

A self-hosted smart home automation platform built on **ASP.NET Core 9 (.NET 9)**, a zero-build **Vue 3** single-page application, **MQTT** IoT integrations, **Jint** JavaScript automation scripts, **OpenCV/ONVIF** camera monitoring, and **Python** services for voice assistance and remote media/HDMI-CEC control.

---

## Overview

- **Backend & Core Engine (`.NET 9` / `C#`)**: Coordinates rooms, devices, sensors, security monitoring, notifications, backup-peer failover, and persistence (`bin/data.json`) from [MyHome.cs](MyHome.cs) and [Program.cs](Program.cs).
- **Frontend SPA (`Vue 3` + `Vue Router 4` + `W3.CSS`)**: Served directly from `UI/` without a JS build step, featuring live updates over WebSockets (`/ws/refresh`), Chart.js sensor dashboards, a floor-plan map view, dynamic `[UiProperty]` object editors, and Monaco Editor with generated TypeScript IntelliSense.
- **Automation & Scripting (`Jint`)**: Event-, sensor-, schedule- (including solar times), and interval-triggered actions in `Systems/Actions/` plus `ScriptDriver` and voice assistant operations.
- **Voice Assistant (`Python` + `ONNX`)**: [Systems/AssistantSystem.cs](Systems/AssistantSystem.cs) pairs with [External/assistantHelper.py](External/assistantHelper.py) using `faster-whisper` (speech-to-text) and `piper` / `onnxruntime` (text-to-speech, models in `External/PiperModel/`).
- **Remote Media/CEC Agent & Embedded Firmware**: [External/Agent/](External/Agent) controls VLC media playback, Wake-on-LAN, HDMI-CEC, and host telemetry over MQTT; [External/MultiSensor/](External/MultiSensor) contains Arduino sensor/LED firmware communicating over serial.

---

## Architecture

### Backend (`Program.cs`, `Controllers/`, `Systems/`, `Models/`, `Utils/`)
- **HTTP & WebSocket APIs**:
  - [Controllers/ApiController.cs](Controllers/ApiController.cs) (`/api/...`): system config, `BackupMode`, logs, map upload/download, notifications, git self-upgrade/restart, audio/TTS streaming (`/api/songs/{fileName}`), reflection subtypes (`/api/types/{typeName}`), and TypeScript definitions (`/api/typescript-models`).
  - [Controllers/RoomsController.cs](Controllers/RoomsController.cs) (`/api/rooms/...`): room & device CRUD, reflection method invocation (`/{roomName}/devices/{deviceName}/{funcName}`), sensor time-series data, MJPEG camera streaming, and ONVIF PTZ control.
  - [Controllers/SystemsController.cs](Controllers/SystemsController.cs) (`/api/systems/...`): subsystem read/update/call, automation action CRUD/trigger, and voice recording upload (`/api/systems/Assistant/processRecord`).
  - [Controllers/WebSocketController.cs](Controllers/WebSocketController.cs) (`/ws/refresh`): ping-pong keepalive and `"refresh"` push notifications on `MyHome.Events`.
- **Authentication**: Implemented in [Program.cs](Program.cs) and [Utils/OpenIdConnect.cs](Utils/OpenIdConnect.cs), supporting SHA-256 password sessions, HMAC-SHA256 JWT tokens (`Authorization` header via `JWT.Builder`), and OpenID Connect.
- **Subsystems (`Systems/`)**:
  - `DevicesSystem`: manages `BaseDriver` (`MqttDriver`, `SwitchMqttDriver`, `LightMqttDriver`, `AcIrMqttDriver`, `MediaAgentMqttDriver`, `SpeakerMqttDriver`, `EwelinkRfDriver`, `TuyaSwitchDriver`, `ScriptDriver`) and `BaseSensor` (`MqttSensor`, `HttpSensor`, `TuyaSensor`, `WifiTrackerSensor`, `Camera`) plus MQTT (`tele/#`, `zigbee2mqtt/#`, `esphome/#`), Ewelink, and Tuya auto-discovery.
  - `SecuritySystem`: room-level arming/delay, camera motion diffing, IP-based presence detection, and alerting (Email via MailKit, ntfy, SMS).
  - `ActionsSystem`: runs `EventTriggeredAction`, `SensorTriggeredAction`, `ScheduleTriggeredAction`, and `TimeTriggeredAction` via `MyHome.ExecuteJint`.
  - `AssistantSystem`: regex `RequestMapping` + `ArgumentMapping` -> Jint `Operations` -> Piper TTS audio playback.
  - `PredictionSystem`: tracks hourly/event-based `NoPresence` probabilities (`bin/probabilities.json`).
- **MQTT Messaging**: [Utils/MqttClientWrapper.cs](Utils/MqttClientWrapper.cs) (`MQTTnet.AspNetCore`) manages reference-counted subscriptions and automatic reconnection.
- **Serialization & Logging**: `Newtonsoft.Json` (`TypeNameHandling.All`, `PreserveReferencesHandling.All`) for state persistence and `[UiProperty]` / `ToUiObject()` UI metadata; `NLog` configured via [nlog.config](nlog.config).

### Frontend (`UI/`)
- Static SPA served by ASP.NET Core `PhysicalFileProvider`, loaded via [UI/index.html](UI/index.html) and [UI/index.js](UI/index.js).
- Uses global UMD builds (`vue.global.prod.js`, `vue-router.global.prod.js`, `w3.css`, `jquery.min.js`, `chart.umd.min.js` + `chartjs-plugin-zoom`, `moment.js`, `RecordRTC.js`) and CDN Monaco Editor.
- Components and pages pair `.js` + `.html` files registered through `setComponent()` in [UI/scripts.js](UI/scripts.js), calling backend routes via [UI/apis.js](UI/apis.js) and refreshing via [UI/websocket.js](UI/websocket.js).

---

## Project Structure

```text
MyHome/
├── Program.cs                  # ASP.NET Core 9 host, auth middleware, static UI, WebSockets
├── MyHome.cs                   # Core singleton, MQTT setup, Jint engine, save/load & update loop
├── MyHome.csproj               # .NET 9 project & NuGet dependencies
├── Controllers/                # ApiController, RoomsController, SystemsController, WebSocketController
├── Models/                     # Config, BackupMode, Room, Notification, SongsManager, Selectors
├── Systems/
│   ├── Actions/                # BaseAction, Event/Sensor/Schedule/TimeTriggeredAction
│   └── Devices/
│       ├── Drivers/            # BaseDriver, Mqtt/*, EwelinkRfDriver, TuyaSwitchDriver, ScriptDriver
│       └── Sensors/            # BaseSensor, Camera, MqttSensor, HttpSensor, TuyaSensor, WifiTrackerSensor
├── Utils/                      # MqttClientWrapper, OpenIdConnect, Extensions, TypescriptExtensions, Ewelink/, Tuya/
├── UI/                         # Zero-build Vue 3 SPA (pages/, components/, external/, apis.js, websocket.js)
├── External/
│   ├── Agent/                  # Python MQTT media/HDMI-CEC/telemetry agent (agent.py, main.py)
│   ├── MultiSensor/            # Arduino sensor & RGB LED firmware (MultiSensor.ino, MultiSensor.h, Settings.h)
│   ├── GenericModule/          # ESP8266 D1 Mini VS Code Arduino config & compiled bin/ artifacts
│   ├── PiperModel/             # ONNX Piper TTS model files
│   ├── assistantHelper.py      # faster-whisper STT + Piper TTS helper subprocess
│   └── cameraCapture.py        # OpenCV frame capture & motion-diff subprocess
├── Dockerfile                  # Multi-stage .NET 9 publish image
├── start.sh                    # Docker launch script mounting repo and installing python3 + OpenCV
├── Start.py                    # Python process watchdog polling /api/status
└── backup.sh                   # Interactive rsync backup script for UI/ and Utils/
```

---

## Running & Deployment

Run from the repository root (required for relative `UI/`, `External/`, `bin/`, and `.git` access via `LibGit2Sharp`):

### Local `.NET 9`
```bash
dotnet build MyHome.csproj
dotnet run -c Release -launch-profile "MyHome"
```
- `MyHome` profile listens on `http://*:5000` (`ASPNETCORE_ENVIRONMENT=Production`).
- `MyHome - Debug` profile listens on `https://localhost:5001;http://localhost:5000` (`Development`).
- Python runtime dependencies (`python3`, `opencv-python` / `python3-opencv`, `numpy`) are needed for `Camera`, and `faster-whisper` + `piper-tts` + `onnxruntime` for `AssistantSystem`.

### Docker ([start.sh](start.sh))
```bash
./start.sh
```
Launches `mcr.microsoft.com/dotnet/sdk:9.0` on port `5000`, mounts `~/MyHome:/MyHome:rw`, installs `python3` and `python3-opencv`, healthchecks `http://localhost:5000/api/status`, and runs `dotnet run -c Release -launch-profile "MyHome"`. (A multi-stage publish [Dockerfile](Dockerfile) is also included.)

### Systemd Watchdog
[External/myhome.service](External/myhome.service) runs [Start.py](Start.py) as a systemd service, restarting `MyHome` if the process exits or `/api/status` stops responding.
