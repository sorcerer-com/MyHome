---
name: mqtt-client
description: >-
  Use this skill when working on MQTT connectivity, MqttClientWrapper, MQTT
  device drivers, MQTT sensors, or MQTT device auto-discovery in MyHome.
---

# MQTT Client, Drivers, Sensors & Auto-Discovery

MyHome uses **MQTTnet** (`MQTTnet.AspNetCore` v5.2.0.1603) wrapped by [MqttClientWrapper.cs](file:///home/hristo/dev/MyHome/Utils/MqttClientWrapper.cs) and hosted on `MyHome.Instance.MqttClient`.

## Connection Lifecycle

- Configured in [Config.cs](file:///home/hristo/dev/MyHome/Models/Config.cs): `MqttServerAddress` (`host[:port]`), `MqttUsername`, `MqttPassword` (Base64-encoded).
- Connected in [MyHome.cs](file:///home/hristo/dev/MyHome/MyHome.cs) `Setup()` as client ID `MyHomeClient-<MachineName>-<ProcessId>` and disconnected in `Stop()`.
- `MyHome.CheckMqttStatus()` raises alerts if disconnected for >1 minute or if no MQTT message arrives within `DevicesSystem.SensorsCheckInterval` minutes.
- `MqttClientWrapper` tracks reference-counted subscriptions (`Dictionary<string, int> Subscriptions`), re-subscribes on reconnect, and auto-reconnects after 1 second on disconnect.

## Writing or Extending MQTT Drivers

Base class: [MqttDriver.cs](file:///home/hristo/dev/MyHome/Systems/Devices/Drivers/Mqtt/MqttDriver.cs) (inherits `BaseDriver`).

- **Topic properties**: Expose `(string topic, string jsonPath)` tuples decorated with `[UiProperty(true, "(topic, json path)")]`.
  - Inbound state topics: register via `this.SetGetTopic(stateName, value)` so topic changes automatically `Unsubscribe`/`Subscribe`.
  - Outbound command topics: store in `this.MqttSetTopics[stateName]`.
  - Online tracking: `OnlineMqttTopic` updates `LastOnline` whenever a message arrives on that topic.
- **State updates**:
  - Override `AcceptPayload(string payload)` if a shared topic must be filtered (e.g., `AcIrMqttDriver` checks `Vendor`).
  - `MqttDriver` parses `jsonPath` with `JToken.SelectToken`, converts `"ON"`/`"OFF"` strings for `bool` states, and calls `NewStateReceived(name, oldValue, newValue)` (return `true` to trigger `SystemChanged` save, `false` for transient telemetry like volume/time).
  - Outbound commands use `SetStateAndSend(name, value)` or `SendState(name, value)` — `SendState` automatically skips publishing if `!IsConnected` or `MyHome.Instance.BackupMode.Enabled` is true, and wraps `value` in a `JObject` when `jsonPath` is non-empty.
- **Existing concrete drivers** in `Systems/Devices/Drivers/Mqtt/`:
  - [SwitchMqttDriver.cs](file:///home/hristo/dev/MyHome/Systems/Devices/Drivers/Mqtt/SwitchMqttDriver.cs) (`ISwitchDriver`, `"ON"`/`"OFF"`)
  - [LightMqttDriver.cs](file:///home/hristo/dev/MyHome/Systems/Devices/Drivers/Mqtt/LightMqttDriver.cs) (`ILightDriver`, extends `SwitchMqttDriver` with `#rrggbb` `Color`)
  - [AcIrMqttDriver.cs](file:///home/hristo/dev/MyHome/Systems/Devices/Drivers/Mqtt/AcIrMqttDriver.cs) (`IAcDriver`, debounced Tasmota IRHVAC JSON)
  - [MediaAgentMqttDriver.cs](file:///home/hristo/dev/MyHome/Systems/Devices/Drivers/Mqtt/MediaAgentMqttDriver.cs) (`IMediaDriver`, `tele/<host>/*` & `cmnd/<host>/media|cec`)
  - [SpeakerMqttDriver.cs](file:///home/hristo/dev/MyHome/Systems/Devices/Drivers/Mqtt/SpeakerMqttDriver.cs) (`ISpeakerDriver`, audio URLs via `/api/songs/{name}`)

## MQTT Sensors & Topic Conventions

- [MqttSensor.cs](file:///home/hristo/dev/MyHome/Systems/Devices/Sensors/MqttSensor.cs) subscribes to `ObservableCollection<(string topic, string jsonPath)> MqttTopics` (handling live add/remove via `CollectionChanged`), extracts values with `SelectToken`, maps `"ON"`/`"OFF"` to bool, and calls `this.AddData(DateTime.Now, data)`.
- [WifiTrackerSensor.cs](file:///home/hristo/dev/MyHome/Systems/Devices/Sensors/WifiTrackerSensor.cs) tracks presence over `BaseMqttTopic` (`tele/<name>`).
- **Topic prefixes in use** (see [DevicesSystem.cs](file:///home/hristo/dev/MyHome/Systems/DevicesSystem.cs) `AutoDiscovery`):
  - **Tasmota-compatible / Python Agent**: `tele/<name>/SENSOR`, `tele/<name>/STATE`, `tele/<name>/RESULT`, `stat/<name>/RESULT`, `cmnd/<name>/<cmd>`
  - **Zigbee2MQTT**: `zigbee2mqtt/#`
  - **ESPHome**: `esphome/#`

## Verification

- Build check: `dotnet build MyHome.csproj`
- Check subscription cleanup: verify any new topic added in `Setup()` or setter is unsubscribed in `Stop()` or via `SetGetTopic`.
- Check backup-mode safety: verify outbound `Publish` calls respect `MyHome.Instance.BackupMode.Enabled` (handled automatically if using `MqttDriver.SendState`).
